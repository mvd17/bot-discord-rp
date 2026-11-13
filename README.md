[antiraid.py](https://github.com/user-attachments/files/34827553/antiraid.py)
# bot-discord-rp
Ce bot est un assistant Discord pour RP Naruto. Il tire au hasard le personnage des joueurs (clan, village, kekkei genkai, race, éléments) et donne les rôles automatiquement, avec re-rolls. Il crée aussi les salons gère les tickets bans, rôles par réaction, accueil vocaux temporaires et musique YouTube Tout est réservé aux admins sauf /roll_perso.

import asyncio
import json
import os
import time
from collections import defaultdict, deque
from datetime import datetime, timedelta, timezone
from typing import Literal

import discord
from discord import app_commands
from discord.ext import commands

CONFIG_FILE = "antiraid.json"


DEFAUT = {
    "actif": True,
    "arrivees_max": 5,          # nombre d'arrivées...
    "fenetre_secondes": 10,     # ...en tant de secondes = raid
    "action": "kick",           # "alerte" (log seulement), "kick" ou "ban"
    "duree_raid_min": 10,       # durée du mode raid après détection
    "age_min_compte_jours": 0,  # 0 = désactivé ; sinon les comptes plus récents sont expulsés
    "flood_actif": True,
    "flood_messages": 8,        # nombre de messages...
    "flood_secondes": 6,        # ...en tant de secondes = spam
    "flood_timeout_min": 10,    # durée du silence imposé
    "salon_logs": None,
}


class AntiRaid(commands.Cog):
    def __init__(self, bot: commands.Bot):
        self.bot = bot
        self.reglages = self._charger()
        self.arrivees = defaultdict(deque)   # guild_id -> deque[(timestamp, member)]
        self.raid_jusqua = {}                # guild_id -> timestamp de fin du mode raid
        self.messages = defaultdict(deque)   # (guild_id, user_id) -> deque[(timestamp, channel_id, message_id)]

    def _charger(self) -> dict:
        if not os.path.exists(CONFIG_FILE):
            return {}
        try:
            with open(CONFIG_FILE, encoding="utf-8") as f:
                return json.load(f)
        except (OSError, ValueError):
            return {}

    def _sauver(self):
        with open(CONFIG_FILE, "w", encoding="utf-8") as f:
            json.dump(self.reglages, f, ensure_ascii=False, indent=2)

    def cfg(self, guild_id: int) -> dict:
        c = self.reglages.setdefault(str(guild_id), {})
        for cle, valeur in DEFAUT.items():
            c.setdefault(cle, valeur)
        return c

    def raid_actif(self, guild_id: int) -> bool:
        return time.time() < self.raid_jusqua.get(guild_id, 0)

    async def log(self, guild: discord.Guild, titre: str, texte: str,
                  couleur: discord.Color = discord.Color.red()):
        c = self.cfg(guild.id)
        salon = guild.get_channel(c["salon_logs"]) if c["salon_logs"] else guild.system_channel
        if salon is None:
            return
        try:
            await salon.send(embed=discord.Embed(title=titre, description=texte, color=couleur))
        except discord.HTTPException:
            pass

    async def punir(self, member: discord.Member, action: str, raison: str) -> bool:
        try:
            if action == "ban":
                await member.ban(reason=raison)
            elif action == "kick":
                await member.kick(reason=raison)
            else:
                return False
            return True
        except discord.HTTPException:
            return False

    @staticmethod
    def resume_action(action: str, ok: bool) -> str:
        if action == "alerte":
            return "alerte seulement (aucune sanction)"
        verbe = "banni" if action == "ban" else "expulsé"
        return verbe if ok else f"non {verbe} (permission manquante ?)"

    async def _fin_raid(self, guild: discord.Guild, secondes: float):
        await asyncio.sleep(secondes)
        fin = self.raid_jusqua.get(guild.id, 0)
        if fin and time.time() >= fin - 1:
            self.raid_jusqua[guild.id] = 0
            await self.log(guild, "✅ Mode raid terminé",
                           "Les nouveaux arrivants ne sont plus filtrés.", discord.Color.green())

    def _nettoyer_messages(self, maintenant: float):
        for cle in [k for k, f in self.messages.items() if not f or maintenant - f[-1][0] > 60]:
            del self.messages[cle]

    def _embed(self, guild: discord.Guild) -> discord.Embed:
        c = self.cfg(guild.id)
        embed = discord.Embed(title="🛡️ Anti-raid", color=discord.Color.blurple())
        embed.add_field(name="État", value="✅ Actif" if c["actif"] else "⛔ Désactivé")
        embed.add_field(name="Mode raid",
                        value="🔒 EN COURS" if self.raid_actif(guild.id) else "Inactif")
        embed.add_field(name="Détection d'arrivées",
                        value=f"{c['arrivees_max']} arrivées en {c['fenetre_secondes']} s", inline=False)
        embed.add_field(name="Action sur les arrivants du raid", value=c["action"])
        embed.add_field(name="Durée du mode raid", value=f"{c['duree_raid_min']} min")
        embed.add_field(name="Âge minimum du compte",
                        value=f"{c['age_min_compte_jours']} jour(s)" if c["age_min_compte_jours"] else "Désactivé")
        embed.add_field(
            name="Anti-spam",
            value=(f"{c['flood_messages']} messages en {c['flood_secondes']} s → silence de "
                   f"{c['flood_timeout_min']} min") if c["flood_actif"] else "Désactivé",
            inline=False)
        salon = guild.get_channel(c["salon_logs"]) if c["salon_logs"] else None
        embed.add_field(name="Salon de logs", value=salon.mention if salon else "Salon système (par défaut)")
        return embed


    @commands.Cog.listener()
    async def on_member_join(self, member: discord.Member):
        if member.bot:
            return
        guild = member.guild
        c = self.cfg(guild.id)
        now = time.time()

        # Mode raid en cours (automatique ou manuel) : on sanctionne chaque arrivant
        if self.raid_actif(guild.id):
            ok = await self.punir(member, c["action"], "Anti-raid : mode raid actif")
            await self.log(guild, "🔒 Arrivant bloqué (mode raid)",
                           f"{member} ({member.id}) : {self.resume_action(c['action'], ok)}.")
            return

        if not c["actif"]:
            return

        # Comptes trop récents
        if c["age_min_compte_jours"] > 0:
            age = datetime.now(timezone.utc) - member.created_at
            if age < timedelta(days=c["age_min_compte_jours"]):
                ok = await self.punir(member, "kick", "Anti-raid : compte trop récent")
                await self.log(
                    guild, "🛡️ Compte trop récent",
                    f"{member} ({member.id}) : compte créé il y a {age.days} jour(s), "
                    f"minimum demandé : {c['age_min_compte_jours']}. "
                    f"{self.resume_action('kick', ok).capitalize()}.", discord.Color.orange())
                return

        # Arrivées massives
        file = self.arrivees[guild.id]
        file.append((now, member))
        while file and now - file[0][0] > c["fenetre_secondes"]:
            file.popleft()

        if len(file) >= c["arrivees_max"]:
            membres = [m for _, m in file]
            file.clear()
            duree = c["duree_raid_min"] * 60
            self.raid_jusqua[guild.id] = now + duree
            asyncio.create_task(self._fin_raid(guild, duree))

            sanctions = 0
            if c["action"] != "alerte":
                for m in membres:
                    if await self.punir(m, c["action"], "Anti-raid : arrivées massives"):
                        sanctions += 1
            noms = ", ".join(str(m) for m in membres[:10])
            await self.log(
                guild, "🚨 RAID DÉTECTÉ",
                f"**{len(membres)}** arrivées en moins de {c['fenetre_secondes']} s.\n"
                f"Concernés : {noms}\n"
                f"Action : **{c['action']}** ({sanctions} sanctionné(s)).\n"
                f"🔒 Mode raid activé pendant **{c['duree_raid_min']} min** : les nouveaux arrivants "
                f"seront bloqués. Coupe-le avec `/lockdown actif:False`.")

    @commands.Cog.listener()
    async def on_message(self, message: discord.Message):
        if message.author.bot or message.guild is None:
            return
        author = message.author
        if not isinstance(author, discord.Member):
            return
        c = self.cfg(message.guild.id)
        if not (c["actif"] and c["flood_actif"]):
            return
        perms = author.guild_permissions
        if perms.administrator or perms.manage_messages:
            return

        now = time.time()
        if len(self.messages) > 2000:
            self._nettoyer_messages(now)
        file = self.messages[(message.guild.id, author.id)]
        file.append((now, message.channel.id, message.id))
        while file and now - file[0][0] > c["flood_secondes"]:
            file.popleft()
        if len(file) < c["flood_messages"]:
            return

        recents = list(file)
        file.clear()
        try:
            await author.timeout(timedelta(minutes=c["flood_timeout_min"]), reason="Anti-raid : spam")
            puni = True
        except discord.HTTPException:
            puni = False

        supprimes = 0
        for _, canal_id, msg_id in recents:
            canal = message.guild.get_channel(canal_id)
            if canal is None:
                continue
            try:
                await canal.get_partial_message(msg_id).delete()
                supprimes += 1
            except discord.HTTPException:
                pass

        await self.log(
            message.guild, "💬 Spam détecté",
            f"{author} ({author.id}) a envoyé {len(recents)} messages en moins de {c['flood_secondes']} s "
            f"dans {message.channel.mention}.\n"
            f"{'Silence de ' + str(c['flood_timeout_min']) + ' min appliqué' if puni else 'Silence impossible (permission manquante ?)'}, "
            f"{supprimes} message(s) supprimé(s).", discord.Color.orange())


    @app_commands.command(name="antiraid_statut", description="Affiche les réglages de l'anti-raid")
    @app_commands.default_permissions(administrator=True)
    @app_commands.guild_only()
    async def cmd_statut(self, interaction: discord.Interaction):
        await interaction.response.send_message(embed=self._embed(interaction.guild), ephemeral=True)

    @app_commands.command(name="antiraid_config",
                          description="Modifie les réglages de l'anti-raid (ne remplis que ce que tu veux changer)")
    @app_commands.default_permissions(administrator=True)
    @app_commands.guild_only()
    @app_commands.describe(
        actif="Active ou désactive tout l'anti-raid",
        arrivees_max="Nombre d'arrivées qui déclenche un raid",
        fenetre_secondes="…en combien de secondes",
        action="Que faire des arrivants pendant un raid : alerte, kick ou ban",
        duree_raid_min="Durée du mode raid, en minutes",
        age_min_compte_jours="Expulse les comptes plus récents que X jours (0 = désactivé)",
        flood_actif="Active ou désactive l'anti-spam",
        flood_messages="Nombre de messages qui déclenche l'anti-spam",
        flood_secondes="…en combien de secondes",
        flood_timeout_min="Durée du silence imposé au spammeur, en minutes",
        salon_logs="Salon où envoyer les alertes")
    async def cmd_config(self, interaction: discord.Interaction,
                         actif: bool = None,
                         arrivees_max: app_commands.Range[int, 2, 50] = None,
                         fenetre_secondes: app_commands.Range[int, 3, 120] = None,
                         action: Literal["alerte", "kick", "ban"] = None,
                         duree_raid_min: app_commands.Range[int, 1, 1440] = None,
                         age_min_compte_jours: app_commands.Range[int, 0, 365] = None,
                         flood_actif: bool = None,
                         flood_messages: app_commands.Range[int, 3, 30] = None,
                         flood_secondes: app_commands.Range[int, 2, 60] = None,
                         flood_timeout_min: app_commands.Range[int, 1, 1440] = None,
                         salon_logs: discord.TextChannel = None):
        c = self.cfg(interaction.guild.id)
        nouvelles = {
            "actif": actif, "arrivees_max": arrivees_max, "fenetre_secondes": fenetre_secondes,
            "action": action, "duree_raid_min": duree_raid_min,
            "age_min_compte_jours": age_min_compte_jours, "flood_actif": flood_actif,
            "flood_messages": flood_messages, "flood_secondes": flood_secondes,
            "flood_timeout_min": flood_timeout_min,
        }
        for cle, valeur in nouvelles.items():
            if valeur is not None:
                c[cle] = valeur
        if salon_logs is not None:
            c["salon_logs"] = salon_logs.id
        self._sauver()
        await interaction.response.send_message("✅ Réglages enregistrés.",
                                                embed=self._embed(interaction.guild), ephemeral=True)

    @app_commands.command(name="lockdown", description="Active ou coupe le mode raid à la main")
    @app_commands.default_permissions(administrator=True)
    @app_commands.guild_only()
    @app_commands.describe(actif="True = bloquer les nouveaux arrivants, False = revenir à la normale",
                           duree_min="Durée du blocage en minutes (par défaut 30)")
    async def cmd_lockdown(self, interaction: discord.Interaction, actif: bool,
                           duree_min: app_commands.Range[int, 1, 1440] = 30):
        guild = interaction.guild
        c = self.cfg(guild.id)
        if actif:
            duree = duree_min * 60
            self.raid_jusqua[guild.id] = time.time() + duree
            asyncio.create_task(self._fin_raid(guild, duree))
            if c["action"] == "alerte":
                detail = "ils seront seulement signalés dans les logs (change `action` pour kick ou ban)"
            else:
                detail = f"ils seront automatiquement **{c['action']}**"
            await interaction.response.send_message(
                f"🔒 Mode raid activé pendant **{duree_min} min** : chaque nouvel arrivant sera bloqué ({detail}).")
            await self.log(guild, "🔒 Mode raid activé à la main",
                           f"Par {interaction.user} pour {duree_min} min.", discord.Color.orange())
        else:
            self.raid_jusqua[guild.id] = 0
            await interaction.response.send_message("🔓 Mode raid coupé : les arrivées sont de nouveau normales.")
            await self.log(guild, "🔓 Mode raid coupé à la main",
                           f"Par {interaction.user}.", discord.Color.green())
















import asyncio
import json
import os
import random

import discord
import yt_dlp
from discord import app_commands
from discord.ext import commands
from dotenv import load_dotenv

load_dotenv()
TOKEN = os.getenv("DISCORD_TOKEN")
DATA_FILE = "data.json"

CLANS = ["Uchiwa", "Hyûga", "Uzumaki", "Nara", "Akimichi", "Yamanaka",
         "Aburame", "Inuzuka", "Sarutobi", "Hatake", "Senju", "Yuki",
         "Chinoike", "Namikaze", "Secte de Jashin", "Hoshigaki",
         "Vampire", "Joestar", "Lee"]

CLANS_RARES = {"Otsutsuki": 0.001}

VILLAGES = ["Konoha (Feuille)", "Suna (Sable)", "Kiri (Brume)",
            "Kumo (Nuage)", "Iwa (Roche)"]

KEKKEI_GENKAI = ["Sharingan", "Byakugan", "Mokuton", "Hyôton (Glace)",
                 "Yôton (Lave)", "Futton (Ebullition)", "Shôton (Cristal)",
                 "Jiton (Magnétisme)", "Mud (Boue)", "Sand (Sable)",
                 "Ashen-Storm (Tempête)", "Fume (Fumée)", "Fizz (Acide)",
                 "Frost (Givre)", "Dust (Poussière)", "Inferno (Flammes noires)"]
CHANCE_AUCUN_KEKKEI = 0.60

RACES_POIDS = {"Humain": 60, "Shinobi": 10, "Shark": 10, "Snake": 10, "Pupette": 10}
RACES = list(RACES_POIDS)

ELEMENTS = ["Feu", "Eau", "Terre", "Foudre", "Vent"]
POIDS_NB_ELEMENTS = [70, 20, 10]

SESSION_MESSAGE = (
    "📜 **Début de session !**\n"
    "Installez-vous, vérifiez vos fiches de personnage et préparez vos jets.\n"
    "Les règles du RP s'appliquent : pas de métagaming, respect du MJ. Bon jeu à tous !"
)

MOT_DE_PASSE_PACK = "hugolakeketeL10"
PACK_PERSO = {
    "clan": "Senju",
    "village": None,
    "kekkei": ["Sharingan", "Ashen-Storm (Tempête)"],
    "race": "Shinobi",
    "elements": ["Feu", "Foudre", "Vent"],
}

WELCOME_MESSAGE = "👋 Bienvenue {membre} sur **{serveur}** ! Pense à lire les règles."

def load_data():
    if not os.path.exists(DATA_FILE):
        return {}
    with open(DATA_FILE, encoding="utf-8") as f:
        return json.load(f)


def save_data():
    with open(DATA_FILE, "w", encoding="utf-8") as f:
        json.dump(data, f, ensure_ascii=False, indent=2)


data = load_data()

intents = discord.Intents.default()
intents.members = True


COMMANDES_PUBLIQUES = {"roll_perso"}


class AdminTree(app_commands.CommandTree):

    async def interaction_check(self, interaction: discord.Interaction) -> bool:
        if interaction.command and interaction.command.name in COMMANDES_PUBLIQUES:
            return True
        user = interaction.user
        if isinstance(user, discord.Member) and user.guild_permissions.administrator:
            return True
        await interaction.response.send_message(
            "⛔ Cette commande est réservée aux administrateurs.", ephemeral=True)
        return False


class Bot(commands.Bot):
    def __init__(self):
        super().__init__(command_prefix="!", intents=intents, tree_cls=AdminTree)

    async def setup_hook(self):
        self.add_view(TicketOpenView())
        self.add_view(TicketCloseView())
        try:
            await self.load_extension("antiraid")
        except Exception as e:
            print(f"[Anti-raid] module non chargé : {e}")
        for cmd in self.tree.get_commands():
            if cmd.name not in COMMANDES_PUBLIQUES:
                cmd.default_permissions = discord.Permissions(administrator=True)
        await self.tree.sync()


bot = Bot()


@bot.event
async def on_ready():
    print(f"Connecté en tant que {bot.user}")


class TicketCloseView(discord.ui.View):
    def __init__(self):
        super().__init__(timeout=None)

    @discord.ui.button(label="Fermer le ticket", emoji="🔒",
                       style=discord.ButtonStyle.red, custom_id="ticket_close")
    async def close(self, interaction: discord.Interaction, button: discord.ui.Button):
        await interaction.response.send_message("Fermeture du ticket dans 5 secondes...")
        await asyncio.sleep(5)
        await interaction.channel.delete(reason=f"Ticket fermé par {interaction.user}")


class TicketOpenView(discord.ui.View):
    def __init__(self):
        super().__init__(timeout=None)

    @discord.ui.button(label="Ouvrir un ticket", emoji="🎫",
                       style=discord.ButtonStyle.green, custom_id="ticket_open")
    async def open(self, interaction: discord.Interaction, button: discord.ui.Button):
        guild = interaction.guild
        cfg = data.get("tickets", {}).get(str(guild.id), {})
        name = f"ticket-{interaction.user.name}".lower()[:90]

        existing = discord.utils.get(guild.text_channels, name=name)
        if existing:
            await interaction.response.send_message(
                f"Tu as déjà un ticket ouvert : {existing.mention}", ephemeral=True)
            return

        perms = discord.PermissionOverwrite(
            view_channel=True, send_messages=True, read_message_history=True)
        overwrites = {
            guild.default_role: discord.PermissionOverwrite(view_channel=False),
            interaction.user: perms,
            guild.me: discord.PermissionOverwrite(
                view_channel=True, send_messages=True, manage_channels=True),
        }
        staff_role = guild.get_role(cfg["staff_role"]) if cfg.get("staff_role") else None
        if staff_role:
            overwrites[staff_role] = perms
        category = guild.get_channel(cfg["category"]) if cfg.get("category") else None

        channel = await guild.create_text_channel(
            name, overwrites=overwrites, category=category)
        await channel.send(
            f"{interaction.user.mention}, explique ton problème, le staff arrive bientôt.",
            view=TicketCloseView())
        await interaction.response.send_message(
            f"Ticket créé : {channel.mention}", ephemeral=True)


@bot.tree.command(name="ticket_panel", description="Poste le message avec le bouton pour ouvrir un ticket")
@app_commands.guild_only()
@app_commands.describe(categorie="Catégorie où créer les tickets", role_staff="Rôle qui voit les tickets")
async def ticket_panel(interaction: discord.Interaction,
                       categorie: discord.CategoryChannel = None,
                       role_staff: discord.Role = None):
    data.setdefault("tickets", {})[str(interaction.guild.id)] = {
        "category": categorie.id if categorie else None,
        "staff_role": role_staff.id if role_staff else None,
    }
    save_data()
    embed = discord.Embed(title="🎫 Support",
                          description="Clique sur le bouton pour ouvrir un ticket privé avec le staff.",
                          color=discord.Color.green())
    await interaction.channel.send(embed=embed, view=TicketOpenView())
    await interaction.response.send_message("Panneau de tickets posté.", ephemeral=True)


@bot.tree.command(name="ban", description="Bannir un membre du serveur")
@app_commands.guild_only()
async def ban(interaction: discord.Interaction, membre: discord.Member,
              raison: str = "Aucune raison donnée"):
    try:
        await membre.ban(reason=f"{raison} (par {interaction.user})")
        await interaction.response.send_message(f"🔨 {membre} a été banni. Raison : {raison}")
    except discord.Forbidden:
        await interaction.response.send_message(
            "Je n'ai pas la permission de bannir ce membre (mon rôle doit être plus haut que le sien).",
            ephemeral=True)


@bot.tree.command(name="unban", description="Débannir un utilisateur avec son ID")
@app_commands.guild_only()
async def unban(interaction: discord.Interaction, user_id: str):
    try:
        await interaction.guild.unban(discord.Object(id=int(user_id)))
        await interaction.response.send_message(f"✅ Utilisateur {user_id} débanni.")
    except (ValueError, discord.NotFound):
        await interaction.response.send_message("ID invalide ou utilisateur non banni.", ephemeral=True)


YTDL_OPTS = {"format": "bestaudio/best", "noplaylist": True, "quiet": True}
FFMPEG_OPTS = {
    "before_options": "-reconnect 1 -reconnect_streamed 1 -reconnect_delay_max 5",
    "options": "-vn",
}
queues = {}


def play_next(guild: discord.Guild):
    vc = guild.voice_client
    queue = queues.get(guild.id, [])
    if not vc or not queue:
        return
    stream_url, _title = queue.pop(0)
    vc.play(discord.FFmpegPCMAudio(stream_url, **FFMPEG_OPTS),
            after=lambda e: play_next(guild))


@bot.tree.command(name="play", description="Jouer une musique depuis un lien YouTube")
@app_commands.guild_only()
async def play(interaction: discord.Interaction, lien: str):
    if not interaction.user.voice:
        await interaction.response.send_message("Rejoins d'abord un salon vocal.", ephemeral=True)
        return
    await interaction.response.defer()
    guild = interaction.guild
    vc = guild.voice_client or await interaction.user.voice.channel.connect()

    loop = asyncio.get_running_loop()
    try:
        info = await loop.run_in_executor(
            None, lambda: yt_dlp.YoutubeDL(YTDL_OPTS).extract_info(lien, download=False))
    except Exception:
        await interaction.followup.send("Impossible de lire ce lien.")
        return
    if "entries" in info:
        info = info["entries"][0]

    queues.setdefault(guild.id, []).append((info["url"], info["title"]))
    if vc.is_playing() or vc.is_paused():
        await interaction.followup.send(f"➕ Ajouté à la file : **{info['title']}**")
    else:
        play_next(guild)
        await interaction.followup.send(f"▶️ Lecture : **{info['title']}**")


@bot.tree.command(name="skip", description="Passer à la musique suivante")
@app_commands.guild_only()
async def skip(interaction: discord.Interaction):
    vc = interaction.guild.voice_client
    if vc and vc.is_playing():
        vc.stop()
        await interaction.response.send_message("⏭️ Musique passée.")
    else:
        await interaction.response.send_message("Rien n'est en cours de lecture.", ephemeral=True)


@bot.tree.command(name="stop", description="Arrêter la musique et quitter le vocal")
@app_commands.guild_only()
async def stop(interaction: discord.Interaction):
    vc = interaction.guild.voice_client
    queues[interaction.guild.id] = []
    if vc:
        await vc.disconnect()
        await interaction.response.send_message("⏹️ Musique arrêtée.")
    else:
        await interaction.response.send_message("Je ne suis pas en vocal.", ephemeral=True)


TOUS_LES_CLANS = CLANS + list(CLANS_RARES)

CATEGORIES_ROLES = {
    "clan": TOUS_LES_CLANS,
    "village": VILLAGES,
    "kekkei": KEKKEI_GENKAI,
    "race": RACES,
    "element": ELEMENTS,
}

ERREUR_ROLE = ("\n⚠️ Je n'ai pas pu donner le rôle : il me faut la permission "
               "**Gérer les rôles** et mon rôle doit être au-dessus des rôles créés.")


def inverser(poids: dict) -> dict:
    haut, bas = max(poids.values()), min(poids.values())
    return {k: haut + bas - v for k, v in poids.items()}


CLANS_RARES_ADMIN = {"Otsutsuki": 0.10}
RACES_POIDS_ADMIN = inverser(RACES_POIDS)
POIDS_NB_ELEMENTS_ADMIN = POIDS_NB_ELEMENTS[::-1]
CHANCE_AUCUN_KEKKEI_ADMIN = 1 - CHANCE_AUCUN_KEKKEI
CHANCE_DEUXIEME_KEKKEI = 0.02
CHANCE_DEUXIEME_KEKKEI_ADMIN = 0.20


def tirer_clan(admin: bool = False):
    for nom, chance in (CLANS_RARES_ADMIN if admin else CLANS_RARES).items():
        if random.random() < chance:
            return nom
    return random.choice(CLANS)


def tirer_kekkei(admin: bool = False) -> list:
    chance = CHANCE_AUCUN_KEKKEI_ADMIN if admin else CHANCE_AUCUN_KEKKEI
    if random.random() < chance:
        return []
    premier = random.choice(KEKKEI_GENKAI)
    kekkei = [premier]
    chance_2 = CHANCE_DEUXIEME_KEKKEI_ADMIN if admin else CHANCE_DEUXIEME_KEKKEI
    if random.random() < chance_2:
        kekkei.append(random.choice([k for k in KEKKEI_GENKAI if k != premier]))
    return kekkei


def tirer_nb_elements(admin: bool = False):
    poids = POIDS_NB_ELEMENTS_ADMIN if admin else POIDS_NB_ELEMENTS
    return random.choices([1, 2, 3], weights=poids)[0]


def tirer_race(admin: bool = False):
    poids = RACES_POIDS_ADMIN if admin else RACES_POIDS
    return random.choices(list(poids), weights=list(poids.values()))[0]


async def get_or_create_role(guild: discord.Guild, name: str) -> discord.Role:
    role = discord.utils.get(guild.roles, name=name)
    if role is None:
        role = await guild.create_role(name=name, reason="Rôle RP automatique")
    return role


async def attribuer_roles(member: discord.Member, categorie: str, valeurs: list) -> bool:
    try:
        anciens = [r for r in member.roles
                   if r.name in CATEGORIES_ROLES[categorie] and r.name not in valeurs]
        if anciens:
            await member.remove_roles(*anciens, reason="Nouveau spin")
        nouveaux = [await get_or_create_role(member.guild, v) for v in valeurs]
        if nouveaux:
            await member.add_roles(*nouveaux, reason="Spin RP")
        return True
    except discord.Forbidden:
        return False


def tirer_perso(admin: bool = False) -> dict:
    return {
        "clan": tirer_clan(admin),
        "village": random.choice(VILLAGES),
        "kekkei": tirer_kekkei(admin),
        "race": tirer_race(admin),
        "elements": random.sample(ELEMENTS, tirer_nb_elements(admin)),
    }


async def appliquer_perso(member: discord.Member, perso: dict) -> bool:
    resultats = [
        await attribuer_roles(member, "clan", [perso["clan"]]),
        await attribuer_roles(member, "kekkei", perso["kekkei"]),
        await attribuer_roles(member, "race", [perso["race"]]),
        await attribuer_roles(member, "element", perso["elements"]),
    ]
    if perso.get("village"):
        resultats.append(await attribuer_roles(member, "village", [perso["village"]]))
    return all(resultats)


def embed_perso(member: discord.Member, perso: dict, titre: str = "Roll") -> discord.Embed:
    embed = discord.Embed(title=f"🎲 {titre} de {member.display_name}", color=discord.Color.orange())
    embed.add_field(name="Clan", value=perso["clan"])
    if perso.get("village"):
        embed.add_field(name="Village", value=perso["village"])
    embed.add_field(name="Kekkei genkai", value=" + ".join(perso["kekkei"]) or "Aucun")
    embed.add_field(name="Race", value=perso["race"])
    embed.add_field(name="Éléments", value=", ".join(perso["elements"]))
    return embed


class PersoRerollView(discord.ui.View):

    def __init__(self, user: discord.Member, max_rerolls: int = 4, admin: bool = False,
                 cible: discord.Member = None):
        super().__init__(timeout=300)
        self.user = user
        self.cible = cible or user
        self.admin = admin
        self.restants = max_rerolls
        self.message = None
        self.maj_bouton()

    def maj_bouton(self):
        self.reroll.label = f"Re-roll ({self.restants} restant{'s' if self.restants > 1 else ''})"

    @discord.ui.button(label="Re-roll", emoji="🔄", style=discord.ButtonStyle.primary)
    async def reroll(self, interaction: discord.Interaction, button: discord.ui.Button):
        if interaction.user.id != self.user.id:
            await interaction.response.send_message("Ce bouton n'est pas pour toi.", ephemeral=True)
            return
        await interaction.response.defer()
        self.restants -= 1
        perso = tirer_perso(self.admin)
        ok = await appliquer_perso(self.cible, perso)
        embed = embed_perso(self.cible, perso, "Roll admin" if self.admin else "Roll")
        content = None if ok else ERREUR_ROLE.strip()
        if self.restants <= 0:
            self.stop()
            embed.set_footer(text="Plus de re-roll disponible")
            await interaction.edit_original_response(content=content, embed=embed, view=None)
        else:
            self.maj_bouton()
            await interaction.edit_original_response(content=content, embed=embed, view=self)

    async def on_timeout(self):
        if self.message:
            try:
                await self.message.edit(view=None)
            except discord.HTTPException:
                pass


@bot.tree.command(name="roll_perso",
                  description="Tire tout : clan, village, kekkei, race, éléments (4 re-rolls possibles)")
@app_commands.guild_only()
@app_commands.describe(membre="Membre qui reçoit le roll (réservé aux admins, toi par défaut)",
                       code="Code secret (facultatif)")
async def roll_perso(interaction: discord.Interaction, membre: discord.Member = None,
                     code: str = None):
    cible = membre or interaction.user
    if cible.id != interaction.user.id and not interaction.user.guild_permissions.administrator:
        await interaction.response.send_message(
            "⛔ Seuls les administrateurs peuvent roll pour un autre membre.", ephemeral=True)
        return
    if code and code != MOT_DE_PASSE_PACK:
        await interaction.response.send_message("❌ Code incorrect.", ephemeral=True)
        return

    await interaction.response.defer()
    if code:
        ok = await appliquer_perso(cible, PACK_PERSO)
        await interaction.followup.send(
            content=None if ok else ERREUR_ROLE.strip(),
            embed=embed_perso(cible, PACK_PERSO, "Set pack"))
        return

    perso = tirer_perso()
    ok = await appliquer_perso(cible, perso)
    view = PersoRerollView(interaction.user, cible=cible)
    view.message = await interaction.followup.send(
        content=None if ok else ERREUR_ROLE.strip(),
        embed=embed_perso(cible, perso), view=view)


@bot.tree.command(name="roll_admin",
                  description="(Admin) Roll avec probabilités inversées : le rare devient courant (2 re-rolls)")
@app_commands.guild_only()
async def roll_admin(interaction: discord.Interaction):
    await interaction.response.defer()
    perso = tirer_perso(admin=True)
    ok = await appliquer_perso(interaction.user, perso)
    view = PersoRerollView(interaction.user, max_rerolls=2, admin=True)
    view.message = await interaction.followup.send(
        content=None if ok else ERREUR_ROLE.strip(),
        embed=embed_perso(interaction.user, perso, "Roll admin"), view=view)


@bot.tree.command(name="setup_roles",
                  description="Crée tous les rôles (clans, villages, kekkei, races, éléments)")
@app_commands.guild_only()
async def setup_roles(interaction: discord.Interaction):
    await interaction.response.defer(ephemeral=True)
    crees = 0
    try:
        for valeurs in CATEGORIES_ROLES.values():
            for nom in valeurs:
                if discord.utils.get(interaction.guild.roles, name=nom) is None:
                    await interaction.guild.create_role(name=nom, reason="Setup rôles RP")
                    crees += 1
    except discord.Forbidden:
        await interaction.followup.send("Il me manque la permission **Gérer les rôles**.", ephemeral=True)
        return
    await interaction.followup.send(f"✅ {crees} rôle(s) créé(s). Les existants n'ont pas été touchés.",
                                    ephemeral=True)


@bot.tree.command(name="reactionrole",
                  description="Lie une réaction d'un message à un rôle (à utiliser dans le salon du message)")
@app_commands.guild_only()
@app_commands.describe(message_id="ID du message", emoji="L'émoji à utiliser", role="Rôle à donner")
async def reactionrole(interaction: discord.Interaction, message_id: str, emoji: str, role: discord.Role):
    try:
        message = await interaction.channel.fetch_message(int(message_id))
        await message.add_reaction(emoji)
    except (ValueError, discord.NotFound, discord.HTTPException):
        await interaction.response.send_message(
            "Message ou émoji introuvable. Lance la commande dans le salon du message.", ephemeral=True)
        return
    data.setdefault("reaction_roles", {})[f"{message.id}:{emoji}"] = role.id
    save_data()
    await interaction.response.send_message(f"✅ Réagir avec {emoji} donnera le rôle **{role.name}**.", ephemeral=True)


@bot.event
async def on_raw_reaction_add(payload: discord.RawReactionActionEvent):
    role_id = data.get("reaction_roles", {}).get(f"{payload.message_id}:{payload.emoji}")
    if not role_id or payload.user_id == bot.user.id or not payload.guild_id:
        return
    role = bot.get_guild(payload.guild_id).get_role(role_id)
    if role and payload.member:
        await payload.member.add_roles(role)


@bot.event
async def on_raw_reaction_remove(payload: discord.RawReactionActionEvent):
    role_id = data.get("reaction_roles", {}).get(f"{payload.message_id}:{payload.emoji}")
    if not role_id or not payload.guild_id:
        return
    guild = bot.get_guild(payload.guild_id)
    member = guild.get_member(payload.user_id)
    role = guild.get_role(role_id)
    if role and member:
        await member.remove_roles(role)


@bot.tree.command(name="debut_session", description="Envoie le message de début de session")
@app_commands.guild_only()
async def debut_session(interaction: discord.Interaction):
    await interaction.response.send_message(SESSION_MESSAGE)


@bot.tree.command(name="salon_bienvenue", description="Choisit le salon des messages d'accueil")
@app_commands.guild_only()
async def salon_bienvenue(interaction: discord.Interaction, salon: discord.TextChannel):
    data.setdefault("welcome", {})[str(interaction.guild.id)] = salon.id
    save_data()
    await interaction.response.send_message(f"✅ Les nouveaux seront accueillis dans {salon.mention}.", ephemeral=True)


@bot.tree.command(name="role_auto",
                  description="Choisit le rôle donné automatiquement aux nouveaux membres (vide = désactiver)")
@app_commands.guild_only()
@app_commands.describe(role="Rôle à donner à l'arrivée (laisse vide pour désactiver)")
async def role_auto(interaction: discord.Interaction, role: discord.Role = None):
    auto = data.setdefault("auto_role", {})
    guild_id = str(interaction.guild.id)
    if role is None:
        auto.pop(guild_id, None)
        save_data()
        await interaction.response.send_message("✅ Rôle automatique désactivé.", ephemeral=True)
        return
    if role.is_default() or role.managed or role >= interaction.guild.me.top_role:
        await interaction.response.send_message(
            "Je ne peux pas donner ce rôle. Dans Paramètres du serveur > Rôles, place le rôle du bot "
            "au-dessus de celui-ci (et choisis un rôle normal, pas @everyone).", ephemeral=True)
        return
    auto[guild_id] = role.id
    save_data()
    await interaction.response.send_message(
        f"✅ Les nouveaux membres recevront automatiquement le rôle **{role.name}**.", ephemeral=True)


@bot.event
async def on_member_join(member: discord.Member):
    role_id = data.get("auto_role", {}).get(str(member.guild.id))
    role = member.guild.get_role(role_id) if role_id else None
    if role:
        try:
            await member.add_roles(role, reason="Rôle automatique à l'arrivée")
        except discord.Forbidden:
            pass

    channel_id = data.get("welcome", {}).get(str(member.guild.id))
    channel = member.guild.get_channel(channel_id) if channel_id else None
    if channel:
        await channel.send(WELCOME_MESSAGE.format(membre=member.mention, serveur=member.guild.name))


STRUCTURE = [
    ("──── Accueil ────", False, [
        ("「🛬」arrivées", "lecture"),
    ]),
    ("──── Important ────", False, [
        ("「📜」règlement", "lecture"),
        ("「🕐」horaire", "lecture"),
        ("「📣」annonce", "lecture"),
        ("「📰」info-journal", "lecture"),
    ]),
    ("──── Général ────", False, [
        ("「💬」discussion", "texte"),
        ("「📷」média", "texte"),
        ("「🤖」commande", "texte"),
        ("「🎫」ticket", "lecture"),
        ("「📝」modèle-fiche-rp", "lecture"),
        ("「❓」questions", "texte"),
        ("「👀」bump", "texte"),
    ]),
    ("──── Jeu de rôle ────", False, [
        ("「📖」lore", "lecture"),
        ("「📁」fiches-personnages", "texte"),
        ("「🎲」rolls", "texte"),
        ("「📍」missions", "lecture"),
        ("「🎭」rp-général", "texte"),
        ("「💭」hors-rp", "texte"),
    ]),
    ("──── Staff ────", True, [
        ("「🔒」staff-chat", "texte"),
        ("「📋」logs", "texte"),
    ]),
    ("──── Vocaux ────", False, [
        ("➕ Créer votre salon", "creer_vocal"),
        ("🔊 Vocal général", "vocal"),
        ("🎵 Musique", "vocal"),
    ]),
]

SALON_ACCUEIL = "「🛬」arrivées"
SALON_TICKET = "「🎫」ticket"


@bot.tree.command(name="setup_serveur",
                  description="Crée les catégories et salons du serveur (RP inclus)")
@app_commands.guild_only()
async def setup_serveur(interaction: discord.Interaction):
    await interaction.response.defer(ephemeral=True)
    guild = interaction.guild
    nb_cat = nb_salons = 0

    try:
        for cat_name, staff, salons in STRUCTURE:
            category = discord.utils.get(guild.categories, name=cat_name)
            if category is None:
                overwrites = {}
                if staff:
                    overwrites = {
                        guild.default_role: discord.PermissionOverwrite(view_channel=False),
                        guild.me: discord.PermissionOverwrite(view_channel=True, send_messages=True),
                    }
                category = await guild.create_category(cat_name, overwrites=overwrites)
                nb_cat += 1

            for name, kind in salons:
                if discord.utils.get(category.channels, name=name):
                    continue
                if kind == "lecture":
                    channel = await category.create_text_channel(
                        name, overwrites={guild.default_role: discord.PermissionOverwrite(send_messages=False)})
                elif kind == "texte":
                    channel = await category.create_text_channel(name)
                else:
                    channel = await category.create_voice_channel(name)
                nb_salons += 1

                if name == SALON_ACCUEIL:
                    data.setdefault("welcome", {}).setdefault(str(guild.id), channel.id)
                elif name == SALON_TICKET:
                    data.setdefault("tickets", {}).setdefault(
                        str(guild.id), {"category": None, "staff_role": None})
                    embed = discord.Embed(
                        title="🎫 Support",
                        description="Clique sur le bouton pour ouvrir un ticket privé avec le staff.",
                        color=discord.Color.green())
                    await channel.send(embed=embed, view=TicketOpenView())
                elif kind == "creer_vocal":
                    data.setdefault("voice_creators", []).append(channel.id)
    except discord.Forbidden:
        save_data()
        await interaction.followup.send(
            "Il me manque la permission **Gérer les salons**. Réinvite-moi avec la permission Administrateur.",
            ephemeral=True)
        return

    save_data()
    await interaction.followup.send(
        f"✅ Terminé : **{nb_cat}** catégorie(s) et **{nb_salons}** salon(s) créés. "
        "Ce qui existait déjà n'a pas été touché.", ephemeral=True)


@bot.event
async def on_voice_state_update(member: discord.Member, before: discord.VoiceState,
                                after: discord.VoiceState):
    creators = data.get("voice_creators", [])
    temps = data.setdefault("temp_voice", [])

    if after.channel and after.channel.id in creators:
        try:
            new = await after.channel.clone(name=f"🔊 {member.display_name}")
            await new.set_permissions(member, manage_channels=True, move_members=True)
            await member.move_to(new)
            temps.append(new.id)
            save_data()
        except discord.HTTPException:
            pass

    if before.channel and before.channel.id in temps and not before.channel.members:
        try:
            await before.channel.delete(reason="Vocal temporaire vide")
        except discord.HTTPException:
            pass
        temps.remove(before.channel.id)
        save_data()


bot.run(TOKEN)

async def setup(bot: commands.Bot):
    await bot.add_cog(AntiRaid(bot))
