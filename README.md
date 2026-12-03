# 2D-BOXING-GAME
import pygame
import random
import math
import array
import sys

# ==========================================
# PART 1: SETTINGS, AUDIO, MAPS, SKINS & PARTICLES
# ==========================================
pygame.mixer.pre_init(22050, -16, 1, 512)
pygame.init()

WIDTH, HEIGHT = 960, 540
FPS = 60
screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("BOXING - 2D Anime Ring Fighter")
clock = pygame.time.Clock()

WHITE = (255, 255, 255)
BLACK = (12, 12, 16)
GOLD = (255, 205, 60)
GREEN = (60, 220, 120)
RED = (235, 50, 65)
BLUE = (55, 165, 255)
CYAN = (70, 235, 255)
GRAY = (48, 52, 64)
LIGHT_GRAY = (185, 195, 210)
SKIN_TONE = (232, 178, 138)
SKIN_DARK = (195, 138, 100)
FLOOR_Y = 445

font_title = pygame.font.SysFont("arial", 56, bold=True)
font_large = pygame.font.SysFont("arial", 34, bold=True)
font_med = pygame.font.SysFont("arial", 21, bold=True)
font_small = pygame.font.SysFont("arial", 16)


def make_tone(freq, dur_ms, vol=0.25, slide=0):
    try:
        sr = 22050
        n = int(sr * dur_ms / 1000)
        buf = array.array("h", [0] * n)
        for i in range(n):
            t = i / sr
            f = max(40, freq + slide * (i / max(1, n)))
            env = max(0.0, 1.0 - (i / max(1, n)))
            buf[i] = int(32767 * vol * env * math.sin(math.tau * f * t))
        return pygame.mixer.Sound(buffer=buf)
    except Exception:
        return None


def make_impact_sfx(bass_freq, dur_ms, vol=0.45, noise_mix=0.35):
    try:
        sr = 22050
        n = int(sr * dur_ms / 1000)
        buf = array.array("h", [0] * n)
        for i in range(n):
            t = i / sr
            prog = i / max(1, n)
            env = (1.0 - prog) ** 1.8
            thud = math.sin(math.tau * max(35, bass_freq * (1.0 - 0.65 * prog)) * t)
            snap = random.uniform(-1.0, 1.0) * (1.0 - min(1.0, prog * 3.5))
            val = (thud * (1.0 - noise_mix) + snap * noise_mix) * env
            buf[i] = int(32767 * vol * max(-1.0, min(1.0, val)))
        return pygame.mixer.Sound(buffer=buf)
    except Exception:
        return None


def make_sea_bgm():
    try:
        sr = 22050
        notes = [
            146.83, 220.00, 261.63, 293.66, 329.63, 293.66, 261.63, 220.00,
            116.54, 174.61, 220.00, 261.63, 293.66, 261.63, 220.00, 174.61,
            130.81, 196.00, 246.94, 293.66, 329.63, 293.66, 246.94, 196.00,
            110.00, 164.81, 220.00, 246.94, 261.63, 246.94, 220.00, 164.81,
        ]
        step_sec = 0.25
        total_n = int(sr * len(notes) * step_sec)
        buf = array.array("h", [0] * total_n)
        for idx, freq in enumerate(notes):
            bass = freq * 0.5 if idx % 4 == 0 else (notes[(idx // 4) * 4] * 0.5)
            start = int(idx * step_sec * sr)
            end = int((idx + 1) * step_sec * sr)
            for i in range(start, min(total_n, end)):
                t = i / sr
                local = (i - start) / max(1, end - start)
                env = math.sin(math.pi * min(1.0, local)) ** 0.6
                pad = math.sin(math.tau * freq * t) * 0.55 + math.sin(math.tau * freq * 1.5 * t) * 0.15
                sub = math.sin(math.tau * bass * t) * 0.30
                buf[i] = int(32767 * 0.14 * (pad * env + sub))
        return pygame.mixer.Sound(buffer=buf)
    except Exception:
        return None


SFX_SWING = make_impact_sfx(210, 65, 0.16, 0.85)
SFX_JAB = make_impact_sfx(130, 95, 0.42, 0.35)
SFX_HOOK = make_impact_sfx(105, 130, 0.50, 0.40)
SFX_SMASH = make_impact_sfx(85, 190, 0.60, 0.45)
SFX_DEMPSEY = make_impact_sfx(65, 290, 0.72, 0.50)
SFX_BLOCK = make_impact_sfx(280, 75, 0.30, 0.20)
SFX_BELL = make_tone(880, 420, 0.22, -40)
BGM_LOOP = make_sea_bgm()

MAPS = [
    {"id": "kamogawa", "name": "KAMOGAWA GYM", "cost": 0, "unlocked": True},
    {"id": "blade", "name": "BLADE REALM", "cost": 25, "unlocked": False},
    {"id": "kamui", "name": "KAMUI DIMENSION", "cost": 45, "unlocked": False},
    {"id": "crimson", "name": "CRIMSON ARENA", "cost": 75, "unlocked": False},
]

SKINS = [
    {"name": "Ippo Makunouchi", "hair": (26, 24, 30), "gloves": (220, 40, 50), "shorts": (240, 240, 245), "belt": (60, 125, 220), "aura": (75, 175, 255), "bonus_hp": 0, "bonus_dmg": 0, "cost": 0, "unlocked": True},
    {"name": "Baki Hanma", "hair": (105, 52, 30), "gloves": (235, 85, 40), "shorts": (28, 30, 42), "belt": (240, 185, 45), "aura": (255, 125, 45), "bonus_hp": 25, "bonus_dmg": 3, "cost": 30, "unlocked": False},
    {"name": "Takeshi Sendo", "hair": (35, 28, 26), "gloves": (225, 45, 55), "shorts": (28, 26, 36), "belt": (175, 115, 210), "aura": (255, 75, 85), "bonus_hp": 50, "bonus_dmg": 6, "cost": 90, "unlocked": False},
    {"name": "Yujiro Ogre", "hair": (195, 30, 38), "gloves": (185, 25, 35), "shorts": (20, 20, 24), "belt": (255, 205, 55), "aura": (245, 45, 55), "bonus_hp": 90, "bonus_dmg": 10, "cost": 135, "unlocked": False},
    {"name": "Takamura Champ", "hair": (22, 22, 28), "gloves": (45, 120, 235), "shorts": (250, 205, 55), "belt": (220, 45, 55), "aura": (255, 215, 65), "bonus_hp": 150, "bonus_dmg": 15, "cost": 250, "unlocked": False},
]


class Particle:
    def __init__(self, x, y, color):
        self.x, self.y = float(x), float(y)
        ang = random.uniform(0, math.tau)
        spd = random.uniform(3.0, 10.5)
        self.vx, self.vy = math.cos(ang) * spd, math.sin(ang) * spd
        self.life = random.randint(12, 24)
        self.color = color
        self.size = random.randint(2, 6)

    def update(self):
        self.x += self.vx
        self.y += self.vy
        self.vy += 0.25
        self.life -= 1

    def draw(self, surface):
        if self.life > 0:
            pygame.draw.circle(surface, self.color, (int(self.x), int(self.y)), self.size)
# ==========================================
# PART 2: IMPACT RINGS & MUSCULAR BOXER CLASS
# ==========================================
# ==========================================
# PART 2: IMPACT RINGS & MUSCULAR BOXER CLASS
# ==========================================
class ImpactRing:
    def __init__(self, x, y, color, max_radius=95, width=7):
        self.x = int(x)
        self.y = int(y)
        self.color = color
        self.radius = 12
        self.max_radius = max_radius
        self.width = width
        self.active = True

    def update(self):
        self.radius += 7
        if self.radius >= self.max_radius:
            self.active = False

    def draw(self, surface):
        if self.active:
            pygame.draw.circle(surface, self.color, (self.x, self.y), self.radius, self.width)
            if self.radius > 28:
                pygame.draw.circle(surface, WHITE, (self.x, self.y), self.radius - 14, max(2, self.width - 4))


class BoxerFighter:
    def __init__(self, x, skin_data, flip, is_player=True, is_boss=False):
        self.start_x = x
        self.is_boss = is_boss
        w = 68 if is_boss else 52
        h = 136 if is_boss else 108
        self.start_y = FLOOR_Y - h
        self.rect = pygame.Rect(x, self.start_y, w, h)

        self.hair_color = skin_data["hair"]
        self.glove_color = skin_data["gloves"]
        self.shorts_color = skin_data["shorts"]
        self.belt_color = skin_data["belt"]
        self.aura_color = skin_data["aura"]
        self.flip = flip
        self.is_player = is_player

        self.vel_y = 0
        self.speed = 6.6
        self.jump_power = -15.5
        self.gravity = 0.8
        self.on_ground = True
        self.walk_cycle = 0.0

        self.max_health = 100
        self.health = 100
        self.punch_dmg = 10
        self.hook_dmg = 15
        self.smash_dmg = 35
        self.dempsey_dmg = 150

        self.attacking = False
        self.attack_type = "jab"
        self.active_hand = "lead"
        self.next_jab_hand = "lead"
        self.attack_timer = 0
        self.attack_duration = 14
        self.attack_cooldown = 0
        self.hit_registered = False
        self.blocking = False
        self.hit_stun = 0

        self.cd_e = 0
        self.max_e = 300
        self.cd_r = 0

    def configure_stats(self, max_hp, punch_dmg, hook_dmg, speed=6.6, smash_dmg=35, dempsey_dmg=150):
        self.max_health = max_hp
        self.health = max_hp
        self.punch_dmg = punch_dmg
        self.hook_dmg = hook_dmg
        self.smash_dmg = smash_dmg
        self.dempsey_dmg = dempsey_dmg
        self.speed = speed
        self.reset_round()

    def reset_round(self):
        self.rect.x = self.start_x
        self.rect.y = self.start_y
        self.vel_y = 0
        self.on_ground = True
        self.health = self.max_health
        self.attacking = False
        self.attack_type = "jab"
        self.active_hand = "lead"
        self.next_jab_hand = "lead"
        self.attack_timer = 0
        self.attack_cooldown = 0
        self.hit_registered = False
        self.blocking = False
        self.hit_stun = 0
        self.cd_e = self.cd_r = 0

    def trigger_punch(self, sfx_on=True):
        if not self.attacking and self.attack_cooldown == 0 and self.hit_stun == 0:
            self.attacking = True
            self.attack_type = "jab"
            self.active_hand = self.next_jab_hand
            self.next_jab_hand = "rear" if self.next_jab_hand == "lead" else "lead"
            self.attack_duration = 13
            self.attack_timer = 13
            self.attack_cooldown = 18
            self.hit_registered = False
            if sfx_on and SFX_SWING:
                SFX_SWING.play()

    def trigger_special(self, kind, target, particles, rings, sfx_on=True):
        if self.hit_stun > 0:
            return
        d = -1 if self.flip else 1

        if kind == "hook" and self.cd_e == 0:
            self.cd_e = self.max_e
            self.attacking = True
            self.attack_type = "hook"
            self.active_hand = "rear"
            self.attack_duration = 16
            self.attack_timer = 16
            self.hit_registered = False
            self.rect.x += d * 65
            if sfx_on and SFX_SWING:
                SFX_SWING.play()
            for _ in range(10):
                particles.append(Particle(self.rect.centerx, self.rect.centery, CYAN))

        elif kind == "smash" and self.cd_r == 0:
            self.cd_r = 300
            self.attacking = True
            self.attack_type = "smash"
            self.active_hand = "rear"
            self.attack_duration = 18
            self.attack_timer = 18
            self.hit_registered = False
            self.rect.x = target.rect.x - d * 55
            self.vel_y = -9
            self.on_ground = False
            if sfx_on and SFX_SWING:
                SFX_SWING.play()
            rings.append(ImpactRing(self.rect.centerx, self.rect.centery, RED, 90, 6))

        elif kind == "dempsey" and self.cd_r == 0:
            self.cd_r = 300
            self.attacking = True
            self.attack_type = "dempsey"
            self.active_hand = "both"
            self.attack_duration = 22
            self.attack_timer = 22
            self.hit_registered = False
            self.rect.x = target.rect.x - d * 52
            if sfx_on and SFX_SWING:
                SFX_SWING.play()
            rings.append(ImpactRing(self.rect.centerx, self.rect.centery, GOLD, 120, 8))
    def update_timers(self):
        if self.cd_e > 0:
            self.cd_e -= 1
        if self.cd_r > 0:
            self.cd_r -= 1

    def move_player(self, keys, target, particles, rings, sfx_on=True, shake_on=True):
        self.update_timers()
        dx = 0
        self.blocking = False

        if self.hit_stun > 0:
            self.hit_stun -= 1
            self.apply_physics()
            return 0

        if not self.attacking:
            if keys[pygame.K_s] and self.on_ground:
                self.blocking = True
            else:
                if keys[pygame.K_q]:
                    dx = -self.speed
                if keys[pygame.K_d]:
                    dx = self.speed
                if keys[pygame.K_SPACE] and self.on_ground:
                    self.vel_y = self.jump_power
                    self.on_ground = False

        self.walk_cycle = self.walk_cycle + 0.25 if (dx != 0 and self.on_ground) else 0
        self.rect.x += int(dx)
        self.face_target(target)
        self.apply_physics()
        return self.handle_attack(target, particles, rings, sfx_on, shake_on)

    def move_bot(self, target, particles, rings, difficulty, sfx_on=True, shake_on=True):
        self.update_timers()
        dx = 0
        self.blocking = False

        if self.hit_stun > 0:
            self.hit_stun -= 1
            self.apply_physics()
            return 0

        dist = abs(self.rect.centerx - target.rect.centerx)
        self.face_target(target)

        block_chance = min(0.80, 0.35 + difficulty * 0.04)
        aggro_chance = min(0.24, 0.08 + difficulty * 0.015)

        if not self.attacking:
            if target.attacking and dist < 135 and random.random() < block_chance:
                self.blocking = True
            elif 120 < dist < 210 and self.cd_e == 0 and random.random() < 0.03:
                self.trigger_special("hook", target, particles, rings, sfx_on)
            elif dist > 90:
                dx = -self.speed if target.rect.centerx < self.rect.centerx else self.speed
                if self.on_ground and random.random() < 0.018:
                    self.vel_y = self.jump_power
                    self.on_ground = False
            else:
                if self.attack_cooldown == 0 and random.random() < aggro_chance:
                    self.trigger_punch(sfx_on)
                elif random.random() < 0.04:
                    dx = self.speed if self.flip else -self.speed

        self.walk_cycle = self.walk_cycle + 0.25 if (dx != 0 and self.on_ground) else 0
        self.rect.x += int(dx)
        self.apply_physics()
        return self.handle_attack(target, particles, rings, sfx_on, shake_on)

    def face_target(self, target):
        if not self.attacking:
            self.flip = target.rect.centerx < self.rect.centerx

    def get_punch_hitbox(self):
        if not self.attacking:
            return None
        w = 105 if self.attack_type in ("smash", "dempsey") else (88 if self.is_boss else 72)
        h = 70 if self.attack_type in ("smash", "dempsey") else 52
        y = self.rect.y + 18
        x = self.rect.left - w + 10 if self.flip else self.rect.right - 10
        return pygame.Rect(x, y, w, h)

    def handle_attack(self, target, particles, rings, sfx_on=True, shake_on=True):
        shake_amt = 0
        if self.attack_cooldown > 0:
            self.attack_cooldown -= 1

        if self.attacking:
            self.attack_timer -= 1
            hitbox = self.get_punch_hitbox()

            if hitbox and not self.hit_registered and hitbox.colliderect(target.rect):
                self.hit_registered = True
                hx, hy = target.rect.centerx, target.rect.y + int(target.rect.height * 0.4)
                d = -1 if self.flip else 1

                if self.attack_type == "dempsey":
                    dmg, ring_col, knock_x, knock_y, stun = self.dempsey_dmg, GOLD, 55, -8, 22
                elif self.attack_type == "smash":
                    dmg, ring_col, knock_x, knock_y, stun = self.smash_dmg, RED, 32, -16, 16
                elif self.attack_type == "hook":
                    dmg, ring_col, knock_x, knock_y, stun = self.hook_dmg, CYAN, 30, -4, 13
                else:
                    dmg, ring_col, knock_x, knock_y, stun = self.punch_dmg, self.glove_color, 20, 0, 10

                if sfx_on:
                    if target.blocking and self.attack_type != "dempsey":
                        snd = SFX_BLOCK
                    elif self.attack_type == "dempsey":
                        snd = SFX_DEMPSEY
                    elif self.attack_type == "smash":
                        snd = SFX_SMASH
                    elif self.attack_type == "hook":
                        snd = SFX_HOOK
                    else:
                        snd = SFX_JAB
                    if snd:
                        snd.play()

                if target.blocking and self.attack_type != "dempsey":
                    target.health = max(0, target.health - max(2, dmg // 4))
                    target.hit_stun = 5
                    for _ in range(10):
                        particles.append(Particle(hx, hy, GOLD))
                else:
                    target.health = max(0, target.health - dmg)
                    target.hit_stun = stun
                    target.rect.x += d * knock_x
                    if knock_y < 0:
                        target.vel_y = knock_y
                        target.on_ground = False
                    rings.append(ImpactRing(hx, hy, ring_col, 135 if dmg >= 35 else 80, 8 if dmg >= 35 else 5))
                    if shake_on:
                        shake_amt = 14 if dmg >= 35 else 5
                    for _ in range(38 if dmg >= 35 else 16):
                        particles.append(Particle(hx, hy, ring_col))
                        particles.append(Particle(hx, hy, WHITE))

            if self.attack_timer <= 0:
                self.attacking = False
        return shake_amt

    def apply_physics(self):
        self.vel_y += self.gravity
        self.rect.y += int(self.vel_y)
        self.rect.left = max(25, self.rect.left)
        self.rect.right = min(WIDTH - 25, self.rect.right)

        if self.rect.bottom >= FLOOR_Y:
            self.rect.bottom = FLOOR_Y
            self.vel_y = 0
            self.on_ground = True
    def draw_glove(self, surface, shoulder_x, shoulder_y, glove_x, glove_y, s, glow_col=None):
        skin = WHITE if self.hit_stun > 6 else SKIN_TONE
        shadow = LIGHT_GRAY if self.hit_stun > 6 else SKIN_DARK
        d = -1 if self.flip else 1

        mid_x = int((shoulder_x + glove_x) * 0.5 - d * 3 * s)
        mid_y = int((shoulder_y + glove_y) * 0.5 + 9 * s)

        pygame.draw.circle(surface, BLACK, (int(shoulder_x), int(shoulder_y)), int(9 * s))
        pygame.draw.circle(surface, skin, (int(shoulder_x), int(shoulder_y)), int(7 * s))

        pygame.draw.line(surface, BLACK, (shoulder_x, shoulder_y), (mid_x, mid_y), int(13 * s))
        pygame.draw.line(surface, shadow, (shoulder_x, shoulder_y + 2), (mid_x, mid_y + 2), int(10 * s))
        pygame.draw.line(surface, skin, (shoulder_x, shoulder_y - 1), (mid_x, mid_y - 1), int(8 * s))

        pygame.draw.line(surface, BLACK, (mid_x, mid_y), (glove_x, glove_y), int(12 * s))
        pygame.draw.line(surface, skin, (mid_x, mid_y), (glove_x, glove_y), int(8 * s))

        ang = math.atan2(glove_y - mid_y, glove_x - mid_x)
        cuff_x = int(glove_x - math.cos(ang) * 9 * s)
        cuff_y = int(glove_y - math.sin(ang) * 9 * s)
        pygame.draw.circle(surface, BLACK, (cuff_x, cuff_y), int(6 * s))
        pygame.draw.circle(surface, WHITE, (cuff_x, cuff_y), int(4 * s))

        if glow_col:
            pygame.draw.circle(surface, glow_col, (glove_x, glove_y), int(16 * s))
        pygame.draw.circle(surface, BLACK, (glove_x, glove_y), int(11 * s))
        pygame.draw.circle(surface, self.glove_color, (glove_x, glove_y), int(9 * s))
        pygame.draw.circle(surface, WHITE, (glove_x - d * int(2 * s), glove_y - int(3 * s)), int(2.5 * s))

    def draw(self, surface):
        cx, top = self.rect.centerx, self.rect.top
        d = -1 if self.flip else 1
        s = 1.25 if self.is_boss else 1.0
        skin = WHITE if self.hit_stun > 6 else SKIN_TONE
        shadow = LIGHT_GRAY if self.hit_stun > 6 else SKIN_DARK
        bob = int(math.sin(pygame.time.get_ticks() * 0.01) * 2)

        if self.is_boss or (self.attacking and self.attack_type != "jab"):
            aura_surf = pygame.Surface((int(90 * s), int(145 * s)), pygame.SRCALPHA)
            pygame.draw.ellipse(aura_surf, (*self.aura_color, 55), (0, 0, int(90 * s), int(145 * s)))
            surface.blit(aura_surf, (cx - int(45 * s), top - int(10 * s)))

        stride = int(math.sin(self.walk_cycle) * 9)
        lfx, lfy = cx - int(14 * s) + stride, self.rect.bottom
        rfx, rfy = cx + int(14 * s) - stride, self.rect.bottom
        hip_y = top + int(72 * s)
        for idx_leg, (fx, fy) in enumerate(((lfx, lfy), (rfx, rfy))):
            hip_x = cx - int(8 * s) if idx_leg == 0 else cx + int(8 * s)
            knee_x = int((hip_x + fx) * 0.5 + d * 4 * s)
            knee_y = int((hip_y + fy) * 0.5)
            pygame.draw.line(surface, BLACK, (hip_x, hip_y), (knee_x, knee_y), int(14 * s))
            pygame.draw.line(surface, skin, (hip_x, hip_y), (knee_x, knee_y), int(10 * s))
            pygame.draw.line(surface, BLACK, (knee_x, knee_y), (fx, fy - 8), int(12 * s))
            pygame.draw.line(surface, skin, (knee_x, knee_y), (fx, fy - 8), int(8 * s))
            pygame.draw.rect(surface, BLACK, (fx - int(7 * s), fy - int(20 * s), int(15 * s), int(20 * s)), border_radius=3)
            pygame.draw.rect(surface, self.belt_color, (fx - int(6 * s), fy - int(19 * s), int(13 * s), int(8 * s)))
            pygame.draw.rect(surface, WHITE, (fx - int(6 * s), fy - int(11 * s), int(15 * s), int(10 * s)), border_radius=2)

        rear_sx = cx - d * int(10 * s)
        rear_sy = top + int(34 * s)
        if not self.attacking:
            if self.blocking:
                self.draw_glove(surface, rear_sx, rear_sy, cx + d * int(22 * s), top + int(18 * s), s)
            else:
                self.draw_glove(surface, rear_sx, rear_sy, cx + d * int(26 * s), top + int(26 * s) + bob, s)
        elif self.active_hand == "lead":
            self.draw_glove(surface, rear_sx, rear_sy, cx + d * int(20 * s), top + int(26 * s), s)

        shorts_rect = pygame.Rect(cx - int(18 * s), top + int(58 * s), int(36 * s), int(26 * s))
        pygame.draw.rect(surface, BLACK, shorts_rect.inflate(4, 4), border_radius=5)
        pygame.draw.rect(surface, self.shorts_color, shorts_rect, border_radius=4)
        stripe_x = cx - d * int(12 * s)
        pygame.draw.line(surface, self.belt_color, (stripe_x, top + int(62 * s)), (stripe_x, top + int(82 * s)), int(3 * s))
        belt_rect = pygame.Rect(cx - int(18 * s), top + int(54 * s), int(36 * s), int(8 * s))
        pygame.draw.rect(surface, BLACK, belt_rect.inflate(3, 3), border_radius=2)
        pygame.draw.rect(surface, self.belt_color, belt_rect, border_radius=2)
        pygame.draw.rect(surface, GOLD, (cx + d * int(2 * s) - int(5 * s), top + int(54 * s), int(10 * s), int(8 * s)), border_radius=2)

        torso_pts = [
            (cx - int(22 * s), top + int(30 * s)),
            (cx - int(10 * s), top + int(24 * s)),
            (cx + int(10 * s), top + int(24 * s)),
            (cx + int(22 * s), top + int(30 * s)),
            (cx + int(16 * s), top + int(55 * s)),
            (cx - int(16 * s), top + int(55 * s)),
        ]
        pygame.draw.polygon(surface, BLACK, [(x + (2 if x > cx else -2), y + (2 if y > top + 38 else -2)) for x, y in torso_pts])
        pygame.draw.polygon(surface, skin, torso_pts)

        pec_y = top + int(35 * s)
        pygame.draw.arc(surface, shadow, (cx - int(16 * s), pec_y - int(4 * s), int(16 * s), int(11 * s)), math.pi, math.tau, int(2 * s))
        pygame.draw.arc(surface, shadow, (cx, pec_y - int(4 * s), int(16 * s), int(11 * s)), math.pi, math.tau, int(2 * s))
        pygame.draw.line(surface, shadow, (cx, top + int(29 * s)), (cx, top + int(53 * s)), int(2 * s))

        for row_i in range(3):
            ay = top + int((41 + row_i * 4.5) * s)
            pygame.draw.line(surface, shadow, (cx - int(7 * s), ay), (cx - int(2 * s), ay), max(1, int(1.5 * s)))
            pygame.draw.line(surface, shadow, (cx + int(2 * s), ay), (cx + int(7 * s), ay), max(1, int(1.5 * s)))

        head_y = top + int(14 * s)
        jaw_pts = [
            (cx - int(12 * s), head_y - int(6 * s)),
            (cx + int(12 * s), head_y - int(6 * s)),
            (cx + d * int(11 * s), head_y + int(7 * s)),
            (cx + d * int(3 * s), head_y + int(14 * s)),
            (cx - d * int(9 * s), head_y + int(9 * s)),
        ]
        pygame.draw.polygon(surface, BLACK, [(x + (2 if x > cx else -2), y + 1) for x, y in jaw_pts])
        pygame.draw.polygon(surface, skin, jaw_pts)

        hair_pts = [
            (cx - int(15 * s), head_y + int(2 * s)),
            (cx - int(20 * s), head_y - int(8 * s)),
            (cx - int(11 * s), head_y - int(6 * s)),
            (cx - int(9 * s), head_y - int(17 * s)),
            (cx - int(1 * s), head_y - int(10 * s)),
            (cx + int(5 * s), head_y - int(18 * s)),
            (cx + int(10 * s), head_y - int(8 * s)),
            (cx + int(19 * s), head_y - int(9 * s)),
            (cx + int(15 * s), head_y + int(2 * s)),
            (cx + d * int(6 * s), head_y - int(3 * s)),
        ]
        pygame.draw.polygon(surface, BLACK, [(x + (2 if x > cx else -2), y - 2) for x, y in hair_pts])
        pygame.draw.polygon(surface, self.hair_color, hair_pts)

        eye_x = cx + d * int(5 * s)
        eye_y = head_y + int(1 * s)
        pygame.draw.polygon(surface, WHITE, [(eye_x - d * int(3 * s), eye_y), (eye_x + d * int(4 * s), eye_y - int(1 * s)), (eye_x + d * int(3 * s), eye_y + int(3 * s))])
        pygame.draw.circle(surface, BLACK, (eye_x + d * int(2 * s), eye_y + int(1 * s)), max(1, int(2 * s)))
        pygame.draw.line(surface, BLACK, (eye_x - d * int(4 * s), eye_y - int(3 * s)), (eye_x + d * int(5 * s), eye_y - int(1 * s)), max(2, int(2.5 * s)))

        if self.is_boss:
            pygame.draw.polygon(surface, GOLD, [(cx - 12, top - 6), (cx - 6, top - 18), (cx, top - 8), (cx + 6, top - 18), (cx + 12, top - 6)])

        lead_sx = cx + d * int(12 * s)
        lead_sy = top + int(38 * s)

        if self.attacking:
            reach = int(68 * s) if self.attack_type in ("smash", "dempsey") else int(58 * s)
            arc_col = GOLD if self.attack_type == "dempsey" else (RED if self.attack_type == "smash" else (CYAN if self.attack_type == "hook" else self.aura_color))
            arc = pygame.Rect(cx - 12 if not self.flip else cx - reach - 12, top + 8, reach + 20, int(72 * s))
            pygame.draw.arc(surface, arc_col, arc, -0.7 if not self.flip else math.pi - 0.9, 1.2 if not self.flip else math.pi + 1.0, 8)

            punch_y = lead_sy - (14 if self.attack_type == "smash" else 2)
            if self.active_hand == "lead":
                self.draw_glove(surface, lead_sx, lead_sy, lead_sx + d * reach, punch_y, s, glow_col=arc_col)
            elif self.active_hand == "rear":
                self.draw_glove(surface, lead_sx, lead_sy, cx + d * int(8 * s), top + int(34 * s), s)
                self.draw_glove(surface, rear_sx, rear_sy, lead_sx + d * reach, punch_y, s, glow_col=arc_col)
            else:
                self.draw_glove(surface, rear_sx, rear_sy, lead_sx + d * (reach - 8), punch_y - 12, s, glow_col=arc_col)
                self.draw_glove(surface, lead_sx, lead_sy, lead_sx + d * reach, punch_y + 8, s, glow_col=arc_col)
        else:
            if self.blocking:
                self.draw_glove(surface, lead_sx, lead_sy, cx + d * int(26 * s), top + int(25 * s), s)
            else:
                self.draw_glove(surface, lead_sx, lead_sy, cx + d * int(36 * s), top + int(36 * s) - bob, s)

        if self.blocking:
            pygame.draw.rect(surface, GOLD, (self.rect.left - 8 if self.flip else self.rect.right + 4, top + 16, 4, int(74 * s)), border_radius=2)


# ==========================================
# PART 3: MAPS, INTRO, SIDE TILES, GEAR & HUD
# ==========================================
_MAP_CACHE = {}
_INTRO_EMBERS = []


def draw_gear(surf, cx, cy, r, teeth, col):
    pygame.draw.circle(surf, col, (cx, cy), r, 8)
    pygame.draw.circle(surf, col, (cx, cy), int(r * 0.45), 5)
    for i in range(teeth):
        a = (i / teeth) * math.tau
        tx = cx + int(math.cos(a) * (r + 8))
        ty = cy + int(math.sin(a) * (r + 8))
        pygame.draw.circle(surf, col, (tx, ty), 7)


def get_map_surface(map_id):
    if map_id in _MAP_CACHE:
        return _MAP_CACHE[map_id]

    bg = pygame.Surface((WIDTH, HEIGHT))
    if map_id == "kamogawa":
        bg.fill((165, 160, 130))
        pygame.draw.rect(bg, (110, 115, 120), (0, 0, WIDTH, 45))
        for wx in (60, 320, 620):
            pygame.draw.rect(bg, (195, 220, 240), (wx, 75, 190, 120))
            pygame.draw.rect(bg, (70, 75, 85), (wx, 75, 190, 120), 4)
        for bx, bcol in ((110, (175, 45, 50)), (200, (175, 45, 50)), (730, (45, 85, 165)), (820, (45, 85, 165))):
            pygame.draw.line(bg, BLACK, (bx, 45), (bx, 105), 3)
            pygame.draw.rect(bg, bcol, (bx - 18, 105, 36, 125), border_radius=8)
        pygame.draw.line(bg, (215, 45, 55), (0, 315), (WIDTH, 315), 5)
        pygame.draw.line(bg, WHITE, (0, 345), (WIDTH, 345), 5)
        pygame.draw.line(bg, (50, 115, 215), (0, 375), (WIDTH, 375), 5)
        pygame.draw.rect(bg, (55, 105, 185), (0, FLOOR_Y, WIDTH, HEIGHT - FLOOR_Y))
        pygame.draw.rect(bg, (95, 150, 230), (0, FLOOR_Y, WIDTH, 8))

    elif map_id == "blade":
        bg.fill((215, 185, 145))
        pygame.draw.circle(bg, (255, 240, 200), (480, 160), 170)
        draw_gear(bg, 190, 250, 110, 14, (175, 145, 110))
        draw_gear(bg, 690, 220, 130, 16, (165, 135, 100))
        draw_gear(bg, 450, 360, 75, 12, (150, 120, 90))
        pygame.draw.rect(bg, (145, 115, 85), (0, FLOOR_Y, WIDTH, HEIGHT - FLOOR_Y))
        pygame.draw.rect(bg, (185, 150, 110), (0, FLOOR_Y, WIDTH, 8))

    elif map_id == "kamui":
        bg.fill((24, 28, 36))
        for px, py, pw, ph in ((40, 190, 95, 260), (170, 260, 85, 190), (690, 230, 95, 220), (820, 175, 105, 275)):
            pygame.draw.rect(bg, (42, 48, 58), (px, py, pw, ph))
            pygame.draw.rect(bg, (75, 85, 100), (px, py, pw, 14))
        pygame.draw.rect(bg, (55, 62, 74), (0, FLOOR_Y, WIDTH, HEIGHT - FLOOR_Y))
        pygame.draw.rect(bg, CYAN, (0, FLOOR_Y, WIDTH, 5))

    else:
        bg.fill((38, 12, 16))
        pygame.draw.circle(bg, (220, 50, 60), (WIDTH // 2, 150), 95)
        for px in range(70, WIDTH, 200):
            pygame.draw.rect(bg, (65, 20, 25), (px, 150, 36, FLOOR_Y - 150))
        pygame.draw.rect(bg, (30, 24, 26), (0, FLOOR_Y, WIDTH, HEIGHT - FLOOR_Y))
        pygame.draw.rect(bg, RED, (0, FLOOR_Y, WIDTH, 6))

    _MAP_CACHE[map_id] = bg
    return bg


def draw_arena(map_id, ox=0, oy=0):
    screen.blit(get_map_surface(map_id), (ox, oy))


def draw_untitled_intro(progress):
    screen.fill((5, 5, 8))
    t = pygame.time.get_ticks() / 1000.0

    if len(_INTRO_EMBERS) < 75:
        _INTRO_EMBERS.append([
            random.uniform(220, WIDTH - 220),
            random.uniform(HEIGHT - 40, HEIGHT + 10),
            random.uniform(-0.7, 0.7),
            random.uniform(-2.8, -1.1),
            random.randint(2, 5),
            random.randint(45, 95),
        ])

    for em in _INTRO_EMBERS[:]:
        em[0] += em[2] + math.sin(t * 6 + em[1] * 0.03) * 0.4
        em[1] += em[3]
        em[5] -= 1
        if em[5] <= 0:
            _INTRO_EMBERS.remove(em)
        else:
            col = GOLD if em[5] > 45 else (235, 115, 25)
            pygame.draw.circle(screen, col, (int(em[0]), int(em[1])), em[4])

    slam = max(0.0, 1.0 - progress * 4.5)
    shake_x = int(random.uniform(-10, 10) * slam)
    shake_y = int(random.uniform(-8, 8) * slam)
    cx, cy = WIDTH // 2 + shake_x, HEIGHT // 2 - 15 + shake_y

    glow = pygame.Surface((560, 220), pygame.SRCALPHA)
    pygame.draw.ellipse(glow, (255, 185, 40, 36), (0, 0, 560, 220))
    screen.blit(glow, (cx - 280, cy - 105))

    pygame.draw.polygon(screen, GOLD, [(cx - 18, cy - 76), (cx - 6, cy - 71), (cx - 14, cy - 68)])
    pygame.draw.polygon(screen, GOLD, [(cx + 18, cy - 76), (cx + 6, cy - 71), (cx + 14, cy - 68)])
    sub_en = font_small.render("C H A M P I O N S H I P   R I N G", True, (195, 195, 205))
    screen.blit(sub_en, sub_en.get_rect(center=(cx, cy - 54)))

    for side in (-1, 1):
        px = cx + side * 225
        pygame.draw.line(screen, WHITE, (px, cy - 38), (px + side * 8, cy + 32), 5)
        for ry in (-24, -4, 16):
            pygame.draw.line(screen, (220, 220, 225), (px + side * 2, cy + ry), (cx + side * 190, cy + ry), 2)

    f_main = pygame.font.SysFont("impact", 92)
    letters = list("BOXING")
    total_w = sum(f_main.size(ch)[0] + 6 for ch in letters)
    cur_x = cx - total_w // 2

    for ch in letters:
        cw, _ = f_main.size(ch)
        mid_x = cur_x + cw // 2
        dist_ratio = abs(mid_x - cx) / max(1, total_w / 2)
        drop = int((1.0 - dist_ratio) * 14)

        g_surf = f_main.render(ch, True, GOLD)
        b_surf = f_main.render(ch, True, (22, 22, 26))
        y_pos = cy - 42 + drop
        for ox, oy in ((-3, -3), (3, -3), (-3, 3), (3, 3), (0, 4)):
            screen.blit(g_surf, (cur_x + ox, y_pos + oy))
        screen.blit(b_surf, (cur_x, y_pos))
        cur_x += cw + 6

    bar_w = 340
    fill_w = int(bar_w * min(1.0, progress))
    pygame.draw.rect(screen, (35, 35, 42), (cx - bar_w // 2, HEIGHT - 78, bar_w, 8), border_radius=4)
    pygame.draw.rect(screen, GOLD, (cx - bar_w // 2, HEIGHT - 78, fill_w, 8), border_radius=4)

    prompt_txt = "CLICK OR PRESS ANY KEY TO ENTER" if progress >= 0.85 else "ENTERING THE RING..."
    p_lbl = font_small.render(prompt_txt, True, GOLD if progress >= 0.85 else LIGHT_GRAY)
    screen.blit(p_lbl, p_lbl.get_rect(center=(cx, HEIGHT - 52)))


def draw_stage_map_bar(current_stage, center_y=92):
    block_start = ((current_stage - 1) // 5) * 5 + 1
    spacing = 82
    start_x = WIDTH // 2 - (spacing * 2)

    pygame.draw.line(screen, GRAY, (start_x, center_y), (start_x + spacing * 4, center_y), 5)

    for i in range(5):
        lvl = block_start + i
        cx = start_x + i * spacing
        is_boss_node = (lvl % 5 == 0)
        radius = 22 if is_boss_node else 18

        if lvl < current_stage:
            fill_col = GREEN
        elif lvl == current_stage:
            fill_col = RED if is_boss_node else GOLD
        else:
            fill_col = GRAY

        pygame.draw.circle(screen, BLACK, (cx, center_y), radius + 3)
        pygame.draw.circle(screen, fill_col, (cx, center_y), radius)
        pygame.draw.circle(screen, WHITE, (cx, center_y), radius, 2)

        lbl = font_small.render("BOSS" if is_boss_node else str(lvl), True, BLACK if fill_col in (GREEN, GOLD) else WHITE)
        screen.blit(lbl, lbl.get_rect(center=(cx, center_y)))


def draw_button(text, rect, mouse_pos, base_color=GRAY, hover_color=BLUE):
    hovered = rect.collidepoint(mouse_pos)
    color = hover_color if hovered else base_color
    pygame.draw.rect(screen, color, rect, border_radius=12)
    pygame.draw.rect(screen, WHITE, rect, 2, border_radius=12)
    label = font_med.render(text, True, WHITE)
    screen.blit(label, label.get_rect(center=rect.center))
    return hovered


def draw_side_tile(lines, rect, mouse_pos, border_col):
    hovered = rect.collidepoint(mouse_pos)
    r = rect.inflate(6, 6) if hovered else rect
    tile = pygame.Surface((r.width, r.height), pygame.SRCALPHA)
    pygame.draw.rect(tile, (18, 20, 26, 220 if hovered else 185), (0, 0, r.width, r.height), border_radius=14)
    screen.blit(tile, r.topleft)
    pygame.draw.rect(screen, WHITE if hovered else border_col, r, 3, border_radius=14)

    total_h = len(lines) * 20
    start_y = r.centery - total_h // 2 + 10
    for i, line in enumerate(lines):
        txt = font_small.render(line, True, WHITE)
        screen.blit(txt, txt.get_rect(center=(r.centerx, start_y + i * 20)))


def draw_big_animated_play(rect, mouse_pos):
    t = pygame.time.get_ticks() / 1000.0
    pulse = int(math.sin(t * 4.5) * 4)
    hovered = rect.collidepoint(mouse_pos)
    boost = 8 if hovered else 0
    btn_r = rect.inflate(pulse + boost, pulse + boost)

    outer = btn_r.inflate(20, 18)
    glow = pygame.Surface((outer.width, outer.height), pygame.SRCALPHA)
    pygame.draw.rect(glow, (55, 165, 255, 70 if not hovered else 110), (0, 0, outer.width, outer.height), border_radius=22)
    screen.blit(glow, outer.topleft)

    core = pygame.Surface((btn_r.width, btn_r.height), pygame.SRCALPHA)
    for y in range(btn_r.height):
        ratio = y / max(1, btn_r.height)
        r = min(255, int((35 if hovered else 20) + 15 * (1 - ratio)))
        g = min(255, int((135 if hovered else 100) + 55 * (1 - ratio)))
        b = min(255, int((230 if hovered else 200) + 25 * (1 - ratio)))
        pygame.draw.line(core, (r, g, b, 245), (0, y), (btn_r.width, y))

    sweep_x = int(((t * 220) % (btn_r.width + 140)) - 70)
    pygame.draw.polygon(core, (255, 255, 255, 55), [(sweep_x, 0), (sweep_x + 36, 0), (sweep_x + 10, btn_r.height), (sweep_x - 26, btn_r.height)])

    mask = pygame.Surface((btn_r.width, btn_r.height), pygame.SRCALPHA)
    pygame.draw.rect(mask, WHITE, (0, 0, btn_r.width, btn_r.height), border_radius=16)
    core.blit(mask, (0, 0), special_flags=pygame.BLEND_RGBA_MIN)
    screen.blit(core, btn_r.topleft)

    pygame.draw.rect(screen, GOLD, btn_r.inflate(-6, -6), 2, border_radius=13)
    pygame.draw.rect(screen, WHITE, btn_r, 3, border_radius=16)

    sh = font_large.render("ENTER RING", True, BLACK)
    lbl = font_large.render("ENTER RING", True, WHITE)
    screen.blit(sh, sh.get_rect(center=(btn_r.centerx + 2, btn_r.centery + 3)))
    screen.blit(lbl, lbl.get_rect(center=btn_r.center))
def draw_settings_gear_btn(rect, mouse_pos):
    hovered = rect.collidepoint(mouse_pos)
    t = pygame.time.get_ticks() / 1000.0
    angle = t * (1.8 if hovered else 0.4)
    cx, cy = rect.center

    tile = pygame.Surface((rect.width, rect.height), pygame.SRCALPHA)
    pygame.draw.rect(tile, (22, 24, 32, 225 if hovered else 190), (0, 0, rect.width, rect.height), border_radius=14)
    screen.blit(tile, rect.topleft)
    pygame.draw.rect(screen, WHITE if hovered else LIGHT_GRAY, rect, 2, border_radius=14)

    outer_r, inner_r = 21, 14
    for i in range(12):
        a = angle + (i / 12.0) * math.tau
        tx = cx + int(math.cos(a) * (outer_r - 1))
        ty = cy + int(math.sin(a) * (outer_r - 1))
        pygame.draw.circle(screen, (225, 228, 232), (tx, ty), 4)
    pygame.draw.circle(screen, (225, 228, 232), (cx, cy), outer_r - 2)
    pygame.draw.circle(screen, (145, 150, 158), (cx, cy), inner_r)
    pygame.draw.circle(screen, (32, 35, 44), (cx, cy), inner_r - 4)

    for i in range(4):
        sa = angle + (i / 4.0) * math.tau + 0.78
        ex = cx + int(math.cos(sa) * (inner_r - 3))
        ey = cy + int(math.sin(sa) * (inner_r - 3))
        pygame.draw.line(screen, (165, 170, 178), (cx, cy), (ex, ey), 3)
    pygame.draw.circle(screen, (28, 30, 38), (cx, cy), 4)


def draw_currency_badges(coins, gems, x=36, y=14, menu_squares=False):
    if menu_squares:
        rx = WIDTH - 148
        for idx, (label, val, col) in enumerate((("COINS", coins, GOLD), ("GEMS", gems, CYAN))):
            r = pygame.Rect(rx, 88 + idx * 100, 112, 88)
            tile = pygame.Surface((r.width, r.height), pygame.SRCALPHA)
            pygame.draw.rect(tile, (18, 20, 26, 200), (0, 0, r.width, r.height), border_radius=14)
            screen.blit(tile, r.topleft)
            pygame.draw.rect(screen, col, r, 3, border_radius=14)

            if label == "COINS":
                pygame.draw.circle(screen, GOLD, (r.centerx, r.y + 22), 9)
            else:
                pygame.draw.polygon(screen, CYAN, [(r.centerx, r.y + 13), (r.centerx + 9, r.y + 22), (r.centerx, r.y + 31), (r.centerx - 9, r.y + 22)])

            lbl_t = font_small.render(label, True, LIGHT_GRAY)
            val_t = font_med.render(str(val), True, col)
            screen.blit(lbl_t, lbl_t.get_rect(center=(r.centerx, r.y + 46)))
            screen.blit(val_t, val_t.get_rect(center=(r.centerx, r.y + 68)))
        return

    pygame.draw.rect(screen, BLACK, (x, y, 165, 34), border_radius=10)
    pygame.draw.rect(screen, GOLD, (x, y, 165, 34), 2, border_radius=10)
    pygame.draw.circle(screen, GOLD, (x + 20, y + 17), 9)
    screen.blit(font_med.render(f"COINS: {coins}", True, GOLD), (x + 36, y + 5))

    gx = x + 175
    pygame.draw.rect(screen, BLACK, (gx, y, 155, 34), border_radius=10)
    pygame.draw.rect(screen, CYAN, (gx, y, 155, 34), 2, border_radius=10)
    pygame.draw.polygon(screen, CYAN, [(gx + 20, y + 8), (gx + 29, y + 17), (gx + 20, y + 26), (gx + 11, y + 17)])
    screen.blit(font_med.render(f"GEMS: {gems}", True, CYAN), (gx + 36, y + 5))


def draw_hud(p1, enemy, stage, coins, gems, equipped_r, map_name, training_mode=False, last_hit_dmg=0):
    bar_w, bar_h = 310, 22

    pygame.draw.rect(screen, BLACK, (36, 22, bar_w, bar_h), border_radius=6)
    p1_fill = int((p1.health / p1.max_health) * bar_w)
    pygame.draw.rect(screen, p1.aura_color, (36, 22, p1_fill, bar_h), border_radius=6)
    pygame.draw.rect(screen, WHITE, (36, 22, bar_w, bar_h), 2, border_radius=6)

    slots = [("E", p1.cd_e, CYAN)]
    if equipped_r == "smash":
        slots.append(("M2/R", p1.cd_r, RED))
    elif equipped_r == "dempsey":
        slots.append(("M2/R", p1.cd_r, GOLD))

    for idx, (key_name, cd_val, col) in enumerate(slots):
        bx = 36 + idx * 116
        sec = math.ceil(cd_val / FPS)
        txt = f"{key_name}: READY" if sec == 0 else f"{key_name}: {sec}s"
        pygame.draw.rect(screen, BLACK, (bx, 74, 108, 22), border_radius=5)
        pygame.draw.rect(screen, GREEN if sec == 0 else col, (bx, 74, 108, 22), 2, border_radius=5)
        screen.blit(font_small.render(txt, True, GREEN if sec == 0 else WHITE), (bx + 8, 75))

    pygame.draw.rect(screen, BLACK, (WIDTH - 36 - bar_w, 22, bar_w, bar_h), border_radius=6)
    en_fill = bar_w if training_mode else int((enemy.health / enemy.max_health) * bar_w)
    pygame.draw.rect(screen, GREEN if training_mode else enemy.aura_color, (WIDTH - 36 - en_fill, 22, en_fill, bar_h), border_radius=6)
    pygame.draw.rect(screen, WHITE, (WIDTH - 36 - bar_w, 22, bar_w, bar_h), 2, border_radius=6)

    p1_txt = font_small.render(f"YOU | HP: {p1.health}/{p1.max_health} | COINS: {coins} | GEMS: {gems}", True, WHITE)
    pygame.draw.rect(screen, (15, 17, 22), (34, 48, p1_txt.get_width() + 10, 20), border_radius=4)
    screen.blit(p1_txt, (39, 49))

    if training_mode:
        en_txt = font_small.render(f"HP: INF | TEST BOT | LAST DMG: {last_hit_dmg}", True, GREEN)
        st_lbl = font_small.render("TRAINING RING", True, GREEN)
    else:
        en_title = f"BOSS LV.{stage}" if enemy.is_boss else f"BOXER LV.{stage}"
        en_txt = font_small.render(f"HP: {enemy.health}/{enemy.max_health} | {en_title}", True, GOLD if enemy.is_boss else WHITE)
        st_lbl = font_small.render(f"STAGE {stage} - {map_name}", True, GOLD)

    en_bg = pygame.Rect(WIDTH - 44 - en_txt.get_width(), 48, en_txt.get_width() + 10, 20)
    pygame.draw.rect(screen, (15, 17, 22), en_bg, border_radius=4)
    screen.blit(en_txt, (en_bg.x + 5, 49))

    st_bg = pygame.Rect(WIDTH // 2 - st_lbl.get_width() // 2 - 8, 56, st_lbl.get_width() + 16, 22)
    pygame.draw.rect(screen, (15, 17, 22), st_bg, border_radius=6)
    screen.blit(st_lbl, st_lbl.get_rect(center=(WIDTH // 2, 67)))
# ==========================================
# PART 4: ENEMY SPAWNER, INPUTS & MENU
# ==========================================
def create_enemy_for_stage(stage):
    is_boss = (stage % 5 == 0)
    bot_skins = [
        {"hair": (35, 28, 26), "gloves": (225, 45, 55), "shorts": (28, 26, 36), "belt": (175, 115, 210), "aura": (255, 75, 85)},
        {"hair": (235, 210, 95), "gloves": (45, 120, 235), "shorts": (45, 85, 165), "belt": (240, 240, 245), "aura": (75, 175, 255)},
        {"hair": (210, 215, 225), "gloves": (55, 185, 115), "shorts": (235, 235, 240), "belt": (30, 30, 35), "aura": (65, 225, 130)},
        {"hair": (20, 20, 26), "gloves": (165, 55, 235), "shorts": (155, 35, 45), "belt": (255, 205, 55), "aura": (200, 95, 255)},
    ]
    sk = bot_skins[(stage - 1) % len(bot_skins)]

    if is_boss:
        boss_num = stage // 5
        boss_hp = 250 + (boss_num - 1) * 100
        boss_skin = {"hair": (195, 30, 38), "gloves": (220, 35, 45), "shorts": (18, 18, 22), "belt": GOLD, "aura": GOLD}
        enemy = BoxerFighter(710, boss_skin, True, is_player=False, is_boss=True)
        enemy.configure_stats(boss_hp, 14 + boss_num * 3, 18 + boss_num * 3, speed=min(8.2, 5.8 + boss_num * 0.4))
    else:
        enemy = BoxerFighter(720, sk, True, is_player=False, is_boss=False)
        enemy.configure_stats(90 + stage * 10, 9 + stage // 2, 15 + stage // 2, speed=min(8.0, 5.5 + stage * 0.22))
    return enemy


def main():
    state = "INTRO"
    intro_timer = 0
    stage = 1
    coins = 0
    gems = 0
    selected_skin = 0
    selected_map = 0

    punch_lvl = 0
    hook_lvl = 0
    hp_lvl = 0
    smash_lvl = 0
    dempsey_lvl = 0

    abil_menu_unlocked = False
    unlocked_abils = {"smash": False, "dempsey": False}
    equipped_r = None

    music_on = True
    sfx_on = True
    shake_on = True
    hard_mode = False
    shake_timer = 0
    training_mode = False
    last_hit_dmg = 0

    def build_player():
        sk = SKINS[selected_skin]
        p = BoxerFighter(185, sk, False, is_player=True, is_boss=False)
        total_hp = 100 + hp_lvl * 25 + sk["bonus_hp"]
        total_punch = 10 + punch_lvl * 3 + sk["bonus_dmg"]
        total_hook = 15 + hook_lvl * 4 + sk["bonus_dmg"]
        total_smash = 35 + smash_lvl * 5
        total_dempsey = 150 + dempsey_lvl * 10
        p.configure_stats(total_hp, total_punch, total_hook, speed=6.8, smash_dmg=total_smash, dempsey_dmg=total_dempsey)
        return p

    p1 = build_player()
    enemy = create_enemy_for_stage(stage)
    particles, rings = [], []
    last_coin_reward = 0
    last_gem_reward = 0

    btn_settings = pygame.Rect(WIDTH - 92, 16, 56, 56)
    btn_maps = pygame.Rect(36, 68, 112, 88)
    btn_skins = pygame.Rect(36, 168, 112, 88)
    btn_shop = pygame.Rect(36, 268, 112, 88)
    btn_abil = pygame.Rect(36, 368, 112, 88)
    btn_train = pygame.Rect(WIDTH - 148, 288, 112, 88)
    btn_play = pygame.Rect(WIDTH // 2 - 140, 235, 310, 92)
    btn_back = pygame.Rect(36, HEIGHT - 62, 160, 44)
    btn_next = pygame.Rect(WIDTH // 2 - 165, 330, 330, 58)
    btn_fight_menu = pygame.Rect(WIDTH // 2 - 58, 14, 116, 36)

    while True:
        clock.tick(FPS)
        mouse_pos = pygame.mouse.get_pos()
        cur_map = MAPS[selected_map]

        if BGM_LOOP:
            if music_on and BGM_LOOP.get_num_channels() == 0:
                BGM_LOOP.play(loops=-1)
            elif not music_on and BGM_LOOP.get_num_channels() > 0:
                BGM_LOOP.stop()

        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                sys.exit()

            if state == "INTRO" and event.type in (pygame.KEYDOWN, pygame.MOUSEBUTTONDOWN):
                if sfx_on and SFX_BELL:
                    SFX_BELL.play()
                state = "MENU"
                continue

            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_ESCAPE:
                    training_mode = False
                    state = "MENU"
                elif state == "FIGHT":
                    if event.key == pygame.K_e:
                        p1.trigger_special("hook", enemy, particles, rings, sfx_on)
                    elif event.key == pygame.K_r and equipped_r:
                        p1.trigger_special(equipped_r, enemy, particles, rings, sfx_on)

            if event.type == pygame.MOUSEBUTTONDOWN and event.button == 3:
                if state == "FIGHT":
                    if equipped_r:
                        p1.trigger_special(equipped_r, enemy, particles, rings, sfx_on)
                    else:
                        p1.trigger_special("hook", enemy, particles, rings, sfx_on)

            if event.type == pygame.MOUSEBUTTONDOWN and event.button == 1:
                if state == "MENU":
                    if btn_settings.collidepoint(mouse_pos):
                        state = "SETTINGS"
                    elif btn_maps.collidepoint(mouse_pos):
                        state = "MAPS"
                    elif btn_play.collidepoint(mouse_pos):
                        if sfx_on and SFX_BELL:
                            SFX_BELL.play()
                        state = "STAGE_MAP"
                    elif btn_skins.collidepoint(mouse_pos):
                        state = "SKINS"
                    elif btn_shop.collidepoint(mouse_pos):
                        state = "SHOP"
                    elif btn_abil.collidepoint(mouse_pos):
                        if abil_menu_unlocked:
                            state = "ABILITIES"
                        elif gems >= 15:
                            gems -= 15
                            abil_menu_unlocked = True
                            state = "ABILITIES"
                    elif btn_train.collidepoint(mouse_pos):
                        training_mode = True
                        last_hit_dmg = 0
                        p1 = build_player()
                        dummy_skin = {"hair": (210, 215, 225), "gloves": (60, 220, 120), "shorts": (40, 45, 55), "belt": GREEN, "aura": GREEN}
                        enemy = BoxerFighter(650, dummy_skin, True, is_player=False, is_boss=False)
                        enemy.configure_stats(999999, 0, 0, speed=0)
                        particles.clear()
                        rings.clear()
                        if sfx_on and SFX_BELL:
                            SFX_BELL.play()
                        state = "FIGHT"

                elif state == "STAGE_MAP":
                    if btn_next.collidepoint(mouse_pos):
                        training_mode = False
                        p1 = build_player()
                        enemy = create_enemy_for_stage(stage)
                        particles.clear()
                        rings.clear()
                        if sfx_on and SFX_BELL:
                            SFX_BELL.play()
                        state = "FIGHT"
                    elif btn_back.collidepoint(mouse_pos):
                        state = "MENU"

                elif state == "FIGHT":
                    if btn_fight_menu.collidepoint(mouse_pos):
                        training_mode = False
                        state = "MENU"
                    else:
                        p1.trigger_punch(sfx_on)

                elif state in ("STAGE_CLEAR", "GAME_OVER"):
                    if btn_next.collidepoint(mouse_pos):
                        training_mode = False
                        p1 = build_player()
                        enemy = create_enemy_for_stage(stage)
                        particles.clear()
                        rings.clear()
                        state = "FIGHT"
                    elif btn_back.collidepoint(mouse_pos):
                        state = "MENU"

                elif state in ("SKINS", "SHOP", "ABILITIES", "MAPS", "SETTINGS") and btn_back.collidepoint(mouse_pos):
                    state = "MENU"

                elif state == "SETTINGS":
                    for i in range(4):
                        tog_btn = pygame.Rect(WIDTH // 2 + 95, 155 + i * 68, 170, 46)
                        if tog_btn.collidepoint(mouse_pos):
                            if i == 0:
                                music_on = not music_on
                                if not music_on and BGM_LOOP:
                                    BGM_LOOP.stop()
                            elif i == 1:
                                sfx_on = not sfx_on
                            elif i == 2:
                                shake_on = not shake_on
                            else:
                                hard_mode = not hard_mode

                elif state == "MAPS":
                    for idx, mp in enumerate(MAPS):
                        card = pygame.Rect(65 + idx * 215, 165, 195, 240)
                        if card.collidepoint(mouse_pos):
                            if mp["unlocked"]:
                                selected_map = idx
                            elif gems >= mp["cost"]:
                                gems -= mp["cost"]
                                mp["unlocked"] = True
                                selected_map = idx

                elif state == "SKINS":
                    for idx, sk in enumerate(SKINS):
                        card = pygame.Rect(60 + idx * 172, 145, 156, 275)
                        if card.collidepoint(mouse_pos):
                            if sk["unlocked"]:
                                selected_skin = idx
                            elif coins >= sk["cost"]:
                                coins -= sk["cost"]
                                sk["unlocked"] = True
                                selected_skin = idx
                elif state == "SHOP":
                    costs = [10 + punch_lvl * 8, 12 + hook_lvl * 8, 10 + hp_lvl * 8]
                    for i in range(3):
                        buy_btn = pygame.Rect(WIDTH // 2 + 95, 175 + i * 82, 170, 52)
                        if buy_btn.collidepoint(mouse_pos) and coins >= costs[i]:
                            coins -= costs[i]
                            if i == 0:
                                punch_lvl += 1
                            elif i == 1:
                                hook_lvl += 1
                            else:
                                hp_lvl += 1

                elif state == "ABILITIES":
                    items = [
                        ("smash", 30, 175, 250 + smash_lvl * 100),
                        ("dempsey", 50, 285, 350 + dempsey_lvl * 100),
                    ]
                    for key_id, gem_cost, ry, upg_cost in items:
                        btn_r = pygame.Rect(WIDTH // 2 + 135, ry + 12, 145, 52)
                        if btn_r.collidepoint(mouse_pos):
                            if unlocked_abils[key_id]:
                                equipped_r = key_id
                            elif gems >= gem_cost:
                                gems -= gem_cost
                                unlocked_abils[key_id] = True
                                equipped_r = key_id

                        if unlocked_abils[key_id]:
                            btn_upg = pygame.Rect(WIDTH // 2 - 25, ry + 12, 150, 52)
                            if btn_upg.collidepoint(mouse_pos) and coins >= upg_cost:
                                coins -= upg_cost
                                if key_id == "smash":
                                    smash_lvl += 1
                                else:
                                    dempsey_lvl += 1

        if state == "INTRO":
            if intro_timer == 0 and sfx_on and SFX_DEMPSEY:
                SFX_DEMPSEY.play()
            intro_timer += 1
            draw_untitled_intro(intro_timer / 150.0)
            if intro_timer >= 165:
                if sfx_on and SFX_BELL:
                    SFX_BELL.play()
                state = "MENU"

        elif state == "MENU":
            draw_arena(cur_map["id"])
            draw_currency_badges(coins, gems, menu_squares=True)
            draw_settings_gear_btn(btn_settings, mouse_pos)

            shadow = font_title.render("BOXING", True, BLACK)
            title = font_title.render("BOXING", True, GOLD)
            screen.blit(shadow, shadow.get_rect(center=(WIDTH // 2, 138)))
            screen.blit(title, title.get_rect(center=(WIDTH // 2 - 3, 135)))

            draw_big_animated_play(btn_play, mouse_pos)

            draw_side_tile(["MAPS"], btn_maps, mouse_pos, CYAN)
            draw_side_tile(["SKINS"], btn_skins, mouse_pos, (180, 95, 250))
            draw_side_tile(["POWER", "SHOP"], btn_shop, mouse_pos, (245, 135, 65))
            abil_lines = ["PEAK", "PUNCH"] if abil_menu_unlocked else ["ABILITIES", "15 GEMS"]
            draw_side_tile(abil_lines, btn_abil, mouse_pos, RED if abil_menu_unlocked else GOLD)
            draw_side_tile(["TEST", "BOT"], btn_train, mouse_pos, GREEN)

            ctrl = font_small.render("CONTROLS: Q/D Move | SPACE Jump | S Block | M1 Jab | E Hook | M2/R Peak Punch", True, WHITE)
            screen.blit(ctrl, ctrl.get_rect(center=(WIDTH // 2, HEIGHT - 20)))

        elif state == "STAGE_MAP":
            draw_arena(cur_map["id"])
            draw_currency_badges(coins, gems)
            draw_stage_map_bar(stage, center_y=150)

            is_b = (stage % 5 == 0)
            st_title = font_large.render(f"STAGE {stage}  |  {cur_map['name']}", True, GOLD)
            sub_txt = f"BOSS BATTLE! ({250 + ((stage // 5) - 1) * 100} HP)  |  REWARD: +2 GEMS" if is_b else f"BOXER LV.{stage}  |  REWARD: +{5 + (stage - 1) * 2} COINS & +1 GEM"
            st_sub = font_med.render(sub_txt, True, RED if is_b else WHITE)

            screen.blit(st_title, st_title.get_rect(center=(WIDTH // 2, 230)))
            screen.blit(st_sub, st_sub.get_rect(center=(WIDTH // 2, 275)))
            draw_button("START FIGHT", btn_next, mouse_pos, (35, 145, 85), GREEN)
            draw_button("MENU", btn_back, mouse_pos, GRAY, BLUE)

        elif state == "FIGHT":
            keys = pygame.key.get_pressed()
            prev_en_hp = enemy.health
            s1 = p1.move_player(keys, enemy, particles, rings, sfx_on, shake_on)

            if training_mode:
                if enemy.hit_stun > 0:
                    enemy.hit_stun -= 1
                enemy.face_target(p1)
                enemy.apply_physics()
                s2 = 0
                if enemy.health < prev_en_hp:
                    last_hit_dmg = prev_en_hp - enemy.health
                    enemy.health = enemy.max_health
            else:
                s2 = enemy.move_bot(p1, particles, rings, stage + (3 if hard_mode else 0), sfx_on, shake_on)

            shake_timer = max(shake_timer, s1, s2)

            ox = random.randint(-6, 6) if shake_timer > 0 else 0
            oy = random.randint(-5, 5) if shake_timer > 0 else 0
            if shake_timer > 0:
                shake_timer -= 1

            for r in rings[:]:
                r.update()
                if not r.active:
                    rings.remove(r)

            for pt in particles[:]:
                pt.update()
                if pt.life <= 0:
                    particles.remove(pt)

            if not training_mode and enemy.health <= 0:
                last_coin_reward = 5 + (stage - 1) * 2
                last_gem_reward = 2 if (stage % 5 == 0) else 1
                coins += last_coin_reward
                gems += last_gem_reward
                stage += 1
                if sfx_on and SFX_BELL:
                    SFX_BELL.play()
                state = "STAGE_CLEAR"
            elif not training_mode and p1.health <= 0:
                state = "GAME_OVER"

            draw_arena(cur_map["id"], ox, oy)
            draw_hud(p1, enemy, stage, coins, gems, equipped_r, cur_map["name"], training_mode, last_hit_dmg)
            draw_button("MENU", btn_fight_menu, mouse_pos, (180, 45, 55), RED)
            p1.draw(screen)
            enemy.draw(screen)
            for r in rings:
                r.draw(screen)
            for pt in particles:
                pt.draw(screen)

            r_label = f"Smash({p1.smash_dmg})" if equipped_r == "smash" else (f"Dempsey({p1.dempsey_dmg})" if equipped_r == "dempsey" else f"Hook({p1.hook_dmg})")
            hint = font_small.render(
                f"Q/D: Move | SPACE: Jump | S: Block | M1: Jab({p1.punch_dmg}) | E: Hook({p1.hook_dmg}) | M2/R: {r_label} | ESC: Menu",
                True,
                LIGHT_GRAY,
            )
            screen.blit(hint, hint.get_rect(center=(WIDTH // 2, HEIGHT - 22)))
        elif state == "STAGE_CLEAR":
            draw_arena(cur_map["id"])
            draw_currency_badges(coins, gems)
            draw_stage_map_bar(stage, center_y=120)
            win_t = font_title.render(f"STAGE {stage - 1} CLEARED!", True, GREEN)
            rew_t = font_large.render(f"+{last_coin_reward} COINS  &  +{last_gem_reward} GEMS!", True, GOLD)
            screen.blit(win_t, win_t.get_rect(center=(WIDTH // 2, 205)))
            screen.blit(rew_t, rew_t.get_rect(center=(WIDTH // 2, 260)))
            draw_button(f"NEXT: STAGE {stage}", btn_next, mouse_pos, (35, 115, 200), BLUE)
            draw_button("MENU", btn_back, mouse_pos, GRAY, BLUE)

        elif state == "GAME_OVER":
            draw_arena(cur_map["id"])
            draw_currency_badges(coins, gems)
            lose_t = font_title.render("DEFEATED!", True, RED)
            sub_t = font_med.render("Equip stronger Skins, upgrade stats, or unlock Peak Punches!", True, WHITE)
            screen.blit(lose_t, lose_t.get_rect(center=(WIDTH // 2, 195)))
            screen.blit(sub_t, sub_t.get_rect(center=(WIDTH // 2, 255)))
            draw_button(f"RETRY STAGE {stage}", btn_next, mouse_pos, (180, 55, 65), RED)
            draw_button("MENU", btn_back, mouse_pos, GRAY, BLUE)

        elif state == "SETTINGS":
            draw_arena(cur_map["id"])
            draw_currency_badges(coins, gems)
            st_h = font_title.render("SETTINGS", True, WHITE)
            screen.blit(st_h, st_h.get_rect(center=(WIDTH // 2, 95)))

            opts = [
                ("RING MUSIC", "Background arena atmosphere", "ON" if music_on else "OFF", music_on),
                ("SOUND FX", "Punches, hooks & Peak Punch impacts", "ON" if sfx_on else "OFF", sfx_on),
                ("HIT FLASH & SHAKE", "Impact burst effects on heavy blows", "ON" if shake_on else "OFF", shake_on),
                ("DIFFICULTY", "Enemy AI reaction & aggression", "HARD" if hard_mode else "NORMAL", not hard_mode),
            ]
            for i, (label_t, sub_t, val_txt, is_green) in enumerate(opts):
                row = pygame.Rect(WIDTH // 2 - 280, 148 + i * 68, 560, 58)
                pygame.draw.rect(screen, BLACK, row, border_radius=12)
                pygame.draw.rect(screen, LIGHT_GRAY, row, 2, border_radius=12)
                screen.blit(font_med.render(label_t, True, WHITE), (row.x + 18, row.y + 8))
                screen.blit(font_small.render(sub_t, True, LIGHT_GRAY), (row.x + 18, row.y + 34))

                tog_btn = pygame.Rect(WIDTH // 2 + 95, 155 + i * 68, 170, 46)
                draw_button(val_txt, tog_btn, mouse_pos, (35, 135, 75) if is_green else (175, 50, 60), BLUE)

            draw_button("BACK", btn_back, mouse_pos, GRAY, BLUE)

        elif state == "MAPS":
            draw_arena(cur_map["id"])
            draw_currency_badges(coins, gems)
            mt = font_title.render("ARENA MAPS (GEMS)", True, CYAN)
            screen.blit(mt, mt.get_rect(center=(WIDTH // 2, 95)))
            for idx, mp in enumerate(MAPS):
                card = pygame.Rect(65 + idx * 215, 165, 195, 240)
                border = GREEN if idx == selected_map else (WHITE if mp["unlocked"] else CYAN)
                pygame.draw.rect(screen, BLACK, card, border_radius=12)
                pygame.draw.rect(screen, border, card, 3, border_radius=12)

                thumb = pygame.transform.smoothscale(get_map_surface(mp["id"]), (165, 95))
                screen.blit(thumb, (card.x + 15, card.y + 18))
                pygame.draw.rect(screen, WHITE, (card.x + 15, card.y + 18, 165, 95), 1)

                nm = font_small.render(mp["name"], True, WHITE)
                status = "EQUIPPED" if idx == selected_map else ("SELECT" if mp["unlocked"] else f"{mp['cost']} GEMS")
                st_lbl = font_med.render(status, True, GREEN if idx == selected_map else CYAN)
                screen.blit(nm, nm.get_rect(center=(card.centerx, card.y + 145)))
                screen.blit(st_lbl, st_lbl.get_rect(center=(card.centerx, card.y + 190)))
            draw_button("BACK", btn_back, mouse_pos, GRAY, BLUE)

        elif state == "SKINS":
            draw_arena(cur_map["id"])
            draw_currency_badges(coins, gems)
            st = font_title.render("BOXER & BAKI SKINS", True, GOLD)
            screen.blit(st, st.get_rect(center=(WIDTH // 2, 85)))
            for idx, sk in enumerate(SKINS):
                card = pygame.Rect(60 + idx * 172, 145, 156, 275)
                border = GREEN if idx == selected_skin else (WHITE if sk["unlocked"] else GRAY)
                pygame.draw.rect(screen, BLACK, card, border_radius=12)
                pygame.draw.rect(screen, border, card, 3, border_radius=12)

                px, py = card.centerx, card.y + 42

                if sk["unlocked"]:
                    aura_s = pygame.Surface((86, 105), pygame.SRCALPHA)
                    pygame.draw.ellipse(aura_s, (*sk["aura"], 45), (0, 0, 86, 105))
                    screen.blit(aura_s, (px - 43, py - 16))

                torso = [(px - 22, py + 24), (px - 10, py + 18), (px + 10, py + 18), (px + 22, py + 24), (px + 15, py + 50), (px - 15, py + 50)]
                pygame.draw.polygon(screen, BLACK, [(x + (2 if x > px else -2), y + 1) for x, y in torso])
                pygame.draw.polygon(screen, SKIN_TONE, torso)
                pygame.draw.arc(screen, SKIN_DARK, (px - 16, py + 25, 16, 10), math.pi, math.tau, 2)
                pygame.draw.arc(screen, SKIN_DARK, (px, py + 25, 16, 10), math.pi, math.tau, 2)
                pygame.draw.line(screen, SKIN_DARK, (px, py + 23), (px, py + 48), 2)
                for r_i in range(3):
                    ay = py + 35 + r_i * 4
                    pygame.draw.line(screen, SKIN_DARK, (px - 7, ay), (px - 2, ay), 1)
                    pygame.draw.line(screen, SKIN_DARK, (px + 2, ay), (px + 7, ay), 1)

                for side in (-1, 1):
                    sh_x, sh_y = px + side * 20, py + 25
                    gl_x, gl_y = px + side * 22, py + 44
                    pygame.draw.line(screen, SKIN_TONE, (sh_x, sh_y), (gl_x, gl_y), 8)
                    pygame.draw.circle(screen, BLACK, (gl_x, gl_y), 10)
                    pygame.draw.circle(screen, sk["gloves"], (gl_x, gl_y), 8)

                pygame.draw.rect(screen, sk["belt"], (px - 16, py + 49, 32, 7), border_radius=2)
                pygame.draw.rect(screen, GOLD, (px - 5, py + 49, 10, 7), border_radius=2)
                pygame.draw.rect(screen, sk["shorts"], (px - 16, py + 56, 32, 22), border_radius=4)
                pygame.draw.line(screen, sk["belt"], (px - 12, py + 58), (px - 12, py + 76), 2)
                pygame.draw.line(screen, sk["belt"], (px + 12, py + 58), (px + 12, py + 76), 2)

                jaw = [(px - 11, py + 2), (px + 11, py + 2), (px + 9, py + 13), (px, py + 19), (px - 9, py + 13)]
                pygame.draw.polygon(screen, BLACK, [(x + (2 if x > px else -2), y + 1) for x, y in jaw])
                pygame.draw.polygon(screen, SKIN_TONE, jaw)
                hair = [
                    (px - 14, py + 7), (px - 18, py - 3), (px - 10, py - 1),
                    (px - 8, py - 12), (px, py - 5), (px + 6, py - 13),
                    (px + 10, py - 2), (px + 18, py - 3), (px + 14, py + 7),
                ]
                pygame.draw.polygon(screen, BLACK, [(x + (2 if x > px else -2), y - 2) for x, y in hair])
                pygame.draw.polygon(screen, sk["hair"], hair)
                for side in (-1, 1):
                    ex = px + side * 5
                    pygame.draw.circle(screen, WHITE, (ex, py + 8), 2)
                    pygame.draw.circle(screen, BLACK, (ex, py + 8), 1)
                    pygame.draw.line(screen, BLACK, (ex - side * 3, py + 4), (ex + side * 3, py + 6), 2)

                nm = font_small.render(sk["name"], True, WHITE)
                hp_stat = font_small.render(f"+{sk['bonus_hp']} HP", True, GREEN)
                dmg_stat = font_small.render(f"+{sk['bonus_dmg']} DMG", True, RED)
                status = "EQUIPPED" if idx == selected_skin else ("SELECT" if sk["unlocked"] else f"{sk['cost']} COINS")
                st_lbl = font_small.render(status, True, GREEN if idx == selected_skin else GOLD)

                screen.blit(nm, nm.get_rect(center=(card.centerx, card.y + 165)))
                screen.blit(hp_stat, hp_stat.get_rect(center=(card.centerx, card.y + 190)))
                screen.blit(dmg_stat, dmg_stat.get_rect(center=(card.centerx, card.y + 213)))
                screen.blit(st_lbl, st_lbl.get_rect(center=(card.centerx, card.y + 245)))
            draw_button("BACK", btn_back, mouse_pos, GRAY, BLUE)

        elif state == "SHOP":
            draw_arena(cur_map["id"])
            draw_currency_badges(coins, gems)
            sh = font_title.render("POWER SHOP", True, GOLD)
            screen.blit(sh, sh.get_rect(center=(WIDTH // 2, 95)))
            items = [
                (f"HEAVY JAB (Lv.{punch_lvl})", f"Base Damage: {10 + punch_lvl * 3} -> {13 + punch_lvl * 3}", 10 + punch_lvl * 8),
                (f"LUNGE HOOK [E] (Lv.{hook_lvl})", f"Base Damage: {15 + hook_lvl * 4} -> {19 + hook_lvl * 4}", 12 + hook_lvl * 8),
                (f"MAX HEALTH (Lv.{hp_lvl})", f"Base Health: {100 + hp_lvl * 25} -> {125 + hp_lvl * 25}", 10 + hp_lvl * 8),
            ]
            for i, (title_s, desc_s, cost) in enumerate(items):
                row = pygame.Rect(WIDTH // 2 - 280, 165 + i * 82, 560, 68)
                pygame.draw.rect(screen, BLACK, row, border_radius=12)
                pygame.draw.rect(screen, WHITE, row, 2, border_radius=12)
                screen.blit(font_med.render(title_s, True, WHITE), (row.x + 18, row.y + 10))
                screen.blit(font_small.render(desc_s, True, LIGHT_GRAY), (row.x + 18, row.y + 40))
                buy_btn = pygame.Rect(WIDTH // 2 + 95, 175 + i * 82, 170, 52)
                draw_button(f"{cost} COINS", buy_btn, mouse_pos, (35, 130, 75) if coins >= cost else GRAY, GREEN)
            draw_button("BACK", btn_back, mouse_pos, GRAY, BLUE)

        elif state == "ABILITIES":
            draw_arena(cur_map["id"])
            draw_currency_badges(coins, gems)
            ab = font_title.render("PEAK PUNCHES [M2 / R]", True, CYAN)
            screen.blit(ab, ab.get_rect(center=(WIDTH // 2, 95)))

            abil_list = [
                ("smash", f"SMASH UPPERCUT (Lv.{smash_lvl})", f"DMG: {35 + smash_lvl * 5} (+5/Lv)  |  5s CD", 30, 175, 250 + smash_lvl * 100),
                ("dempsey", f"DEMPSEY BLOW (Lv.{dempsey_lvl})", f"DMG: {150 + dempsey_lvl * 10} (+10/Lv)  |  5s CD", 50, 285, 350 + dempsey_lvl * 100),
            ]
            for key_id, title_a, desc_a, gem_cost, ry, upg_cost in abil_list:
                owned = unlocked_abils[key_id]
                is_eq = (equipped_r == key_id)
                row = pygame.Rect(WIDTH // 2 - 310, ry, 620, 76)
                pygame.draw.rect(screen, BLACK, row, border_radius=12)
                pygame.draw.rect(screen, GREEN if is_eq else (WHITE if owned else CYAN), row, 2, border_radius=12)
                screen.blit(font_med.render(title_a, True, WHITE), (row.x + 16, row.y + 12))
                screen.blit(font_small.render(desc_a, True, LIGHT_GRAY), (row.x + 16, row.y + 44))

                if owned:
                    btn_upg = pygame.Rect(WIDTH // 2 - 25, ry + 12, 150, 52)
                    draw_button(f"+UPG {upg_cost}", btn_upg, mouse_pos, (35, 130, 75) if coins >= upg_cost else GRAY, GREEN)

                btn_r = pygame.Rect(WIDTH // 2 + 135, ry + 12, 145, 52)
                lbl = "EQUIPPED" if is_eq else ("EQUIP" if owned else f"{gem_cost} GEMS")
                col = GREEN if is_eq else (BLUE if owned else ((25, 110, 145) if gems >= gem_cost else GRAY))
                draw_button(lbl, btn_r, mouse_pos, col, CYAN)

            draw_button("BACK", btn_back, mouse_pos, GRAY, BLUE)

        pygame.display.flip()


if __name__ == "__main__":
    main()
