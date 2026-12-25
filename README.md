# Ekip

Claude Code için küçük bir ajan ekibi. **"Ekip ile yap: ..."** de; ana oturum işi böler, dağıtır, sonucu kontrol eder.

| Rol | Model | Görev |
|---|---|---|
| Lider (ana oturum) | oturumun modeli | plan, zor kod, son kontrol |
| `uygulayici` | Sonnet | verilen dosyalarda rutin kod |
| `inceleyici` | Sonnet, doğrulamada Opus | inceleme, hata hipotezi, doğrulama (yazmaması talimatla sağlanır) |
| `arastirmaci` | Sonnet | web araştırması |
| Gemini (`agy`, isteğe bağlı) | Neon medium | tek geniş araştırma, görsel; Claude kotası harcamaz |

Küçük işlerde lider ekip kurmaz, tek başına yapar.

## Kurulum

```
/plugin marketplace add Tosyaliemir/ekip
/plugin install ekip@ekip
```

Hook, Node.js ya da ortam değişkeni gerekmez. Elle çağırmak için: `/ekip:ekip <görev>`.

Gemini için [Antigravity CLI](https://antigravity.google) kurulu ve giriş yapılmış olmalı (`agy models` ile dene). Yoksa araştırmayı `arastirmaci` yapar.

## Lisans

MIT
