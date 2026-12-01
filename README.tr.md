# solidcraft-kickstarter

Donanım / CAD projeleri için bir Claude skill'i: proje başlangıcından parametrik SolidCraft revizyonlarına ve STEP / 3MF çıktısına kadar tek iş akışı.

English: [README.md](README.md) · Fusion 360 kardeşi: [fusion-kickstarter](https://github.com/kalkanozgur/fusion-kickstarter)

| Mod | Ne yapar |
|---|---|
| A — Proje başlat | İngilizce adlı modüler iskelet (firmware / pcb / mechanical / software / research), README EN+TR, `CLAUDE.md`, `HANDOFF.md`, devlog, CHANGELOG, ADR, git (+ opsiyonel LFS). Proje dokümanları İngilizce veya Türkçe (`DOC_LANG`) |
| B — SolidCraft parametrik | SolidCraft MCP ile adım adım, onaylı tasarım revizyonu: çalışma kopyası + checkpoint, parametreler, `measure` / çakışma / boşluk kontrolleri, parametre taraması, STEP çıktısı + birebir karşılaştırma, diff'lenebilir JSON tasarım, küçük tarif kütüphanesi |

Mod B, Mod A'nın kurduğu yapıya yazar (`mechanical/cad/<model>.json` + `<model>.md`, `mechanical/export/step/`, devlog, ADR, HANDOFF).

## Gereksinimler
- Bilgisayar erişimi olan Claude (masaüstü uygulaması / Claude Code)
- MCP sunucusu bağlı SolidCraft (Mod B için)
- `git` (opsiyonel `git lfs`)

## Kurulum
**Claude uygulaması:** [Releases](../../releases)'ten `solidcraft-kickstarter.zip` indir → Ayarlar → Capabilities → Skills → Upload.

**Claude Code:**
```bash
git clone https://github.com/kalkanozgur/solidcraft-kickstarter ~/.claude/skills/solidcraft-kickstarter
```

## İlk çalıştırma
Claude bir kez sorar:
| Ayar | Anlam |
|---|---|
| `ROOT` | Projelerin kök klasörü |
| `DOC_LANG` | `en` veya `tr`: projelere yazılan dokümanların dili |
| `RECIPE_LIB` | Ortak tarif kütüphanesinin yeri (`recipes/`'ten kopyalanır) |
| `LOG_ROOT` | Opsiyonel: oturum logları |

Soruyu atlamak için bunları global `CLAUDE.md` / hafızaya yaz.

## Yapı
```
SKILL.md                            # yönlendirici + ortak kurallar + mod A↔B eşleşmesi
references/project-skeleton.md      # Mod A şablonları
references/solidcraft-workflow.md   # Mod B kuralları
references/session-log.md           # opsiyonel oturum logu
recipes/                            # SolidCraft komut tarifleri (INDEX.md + *.json)
```

## Lisans
MIT, bkz. [LICENSE](LICENSE).
