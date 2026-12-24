# Checklist de Publicação na Google Play Console — Ancap Tycoon

**Application ID**: `br.com.alloysd.ancaptycoon`  
**Versão atual**: `versionCode = 1` / `versionName = "1.0"`  
**minSdk**: `26` (Android 8.0) | **targetSdk / compileSdk**: `37`

---

## 1. Arquivos Prontos na Pasta `store/`

| Recurso | Arquivo | Especificação Play Console | Status |
|---|---|---|---|
| **Ícone do app** | `store/play_store/app_icon_512x512.png` | 512 × 512 px, PNG 32 bits (< 1 MB) | Pronto |
| **Recurso gráfico (Feature Graphic)** | `store/play_store/feature_graphic_1024x500.png` | 1024 × 500 px, PNG RGB (obrigatório) | Pronto |
| **Vídeo demo (YouTube)** | `store/ancap_tycoon_demo_youtube_1080p.mp4` | 1920 × 1080 px, 42s, 30 fps, H.264/AAC | Pronto |
| **Miniatura do vídeo YouTube** | `store/play_store/youtube_thumbnail_1280x720.jpg` | 1280 × 720 px, JPEG | Pronto |
| **Capturas de tela (Smartphone)** | `store/play_store/screenshots/phone/01..06.png` | 6 imagens, 1080 × 1920 px (9:16) | Pronto |
| **Capturas de tela (Tablet 7" e 10")** | `store/play_store/screenshots/tablet_10in/01..04.png` | 4 imagens, 1920 × 1200 px (16:10) | Pronto |
| **Textos da loja (PT-BR / EN / ES)** | `store/play_store/store_listing_*.md` | Título ≤30, Curta ≤80, Completa ≤4000 | Pronto |
| **Política de Privacidade** | `store/play_store/privacy_policy.md` e `.html` | Hospedar URL pública e colar no Play Console | Pronto |
| **Conquistas Google Play Games** | `GooglePlayGames/achievements_google_play/conquistas.zip` | 20 conquistas + CSVs de localização | Existente |

> **Como anexar o vídeo na Play Store**: faça upload de `store/ancap_tycoon_demo_youtube_1080p.mp4` no YouTube (Público ou Não listado, sem restrição de idade, monetização desativada), defina `youtube_thumbnail_1280x720.jpg` como miniatura e cole a URL do vídeo no campo **Vídeo** da ficha da loja no Play Console.

---

## 2. Formulário de Segurança dos Dados (Data Safety)

Com base no `AndroidManifest.xml` e nas dependências reais do `app/build.gradle.kts` (`play-services-ads`, `play-services-games-v2`, `play-services-nearby`, `firebase-messaging`, `user-messaging-platform`):

### Coleta e Compartilhamento de Dados
- **O app coleta ou compartilha dados obrigatórios do usuário?** → **Sim** (via SDKs do Google: AdMob, Firebase Cloud Messaging e Google Play Games).
- **Todos os dados coletados são criptografados em trânsito?** → **Sim** (HTTPS/TLS padrão dos SDKs Google).
- **Você oferece uma forma de os usuários solicitarem a exclusão de dados?** → **Sim** (dados locais apagáveis ao desinstalar/limpar dados; dados do Google Play Games gerenciáveis pela Conta Google; e-mail de suporte na Política de Privacidade).

### Tipos de Dados a Declarar
1. **Localização → Localização aproximada (`ACCESS_COARSE_LOCATION`)**:
   - **Coletado?** **Não** (marque apenas se algum SDK enviar localização; o recurso **Operação Regional GPS** resolve cidade/estado via `Geocoder` exclusivamente no dispositivo e não envia coordenadas a servidores). *Obs.: se o AdMob usar localização aproximada para anúncios, declare como Coletado/Compartilhado opcional para Publicidade ou Marketing.*
2. **IDs do dispositivo ou outros IDs** (Advertising ID / Firebase Installation & FCM Token / Play Games Player ID):
   - **Coletado**: Sim | **Compartilhado**: Sim (Google AdMob / Firebase / Play Games)
   - **Finalidades**: Funcionalidade do app (notificações push e cloud save), Publicidade ou marketing (AdMob), Análise / Prevenção a fraudes.
   - **Opcional ou obrigatório**: Obrigatório para funcionalidade básica / Opcional para anúncios personalizados (consentimento GDPR/UMP).
3. **Atividade no app / Interações no app** (conquistas, pontuações em placares, impressões de anúncios):
   - **Coletado**: Sim | **Compartilhado**: Sim (Google Play Games / Google AdMob)
   - **Finalidades**: Funcionalidade do app (conquistas, placares e nuvem), Publicidade ou marketing.
4. **Informações e desempenho do app** (diagnósticos / registros de falha padrão dos SDKs Google):
   - **Coletado**: Sim (via Google Play Services / AdMob) | **Finalidades**: Análise e estabilidade.

### Dados que o app NÃO coleta
- Nome real, e-mail pessoal, endereço físico, telefone, dados financeiros/bancários, fotos/vídeos, contatos, SMS ou histórico de navegação.
- O recurso **Encontro Clandestino (Bluetooth / Wi-Fi Direct)** usa `Nearby Connections` ponto a ponto local (`neverForLocation`) e não transmite dados para servidores.

---

## 3. Justificativa de Permissões (`AndroidManifest.xml`)

| Permissão | Uso no App | Obrigatória para jogar? |
|---|---|---|
| `INTERNET` / `ACCESS_NETWORK_STATE` | Sincronização com Google Play Games, anúncios premiados AdMob e notificações FCM. | Sim |
| `ACCESS_COARSE_LOCATION` | **Operação Regional (GPS)**: identifica apenas cidade e estado localmente para personalizar nomes de rotas e Mercado Paralelo. | Não (100% opcional) |
| `BLUETOOTH_SCAN`, `BLUETOOTH_ADVERTISE`, `BLUETOOTH_CONNECT`, `NEARBY_WIFI_DEVICES` | **Encontro Clandestino (P2P)**: descobre e conecta dois aparelhos próximos offline para Dead Drop (+20%) e Leilão Clandestino. Flags `neverForLocation` já configuradas no manifesto. | Não (100% opcional) |
| `POST_NOTIFICATIONS` | Alertas de Blitz Fiscal em segundo plano, promoções e chamadas de ação configuráveis no app. | Não (opcional) |
| `VIBRATE` | Resposta tátil (configurável nas opções de Som e Vibração). | Não |

---

## 4. Classificação Indicativa (IARC) & Público-Alvo

- **Público-alvo recomendado**: **13+ anos** (ou **16+ / 18+** para evitar requisitos COPPA/Famílias no AdMob). **Não** marque crianças menores de 13 anos.
- **Conteúdo do questionário IARC**:
  - Violência: Não.
  - Linguagem imprópria: Não.
  - Referências humorísticas/satíricas a contrabando, impostos, charutos/uísque e propina em texto estilizado: responder honestamente conforme o questionário IARC (referência leve a álcool/tabaco em texto fictício sem uso realista).
  - Apostas simuladas: o **Leilão Clandestino** usa exclusivamente dinheiro fictício do jogo, sem compras reais nem prêmios em dinheiro real — **não** é jogo de azar com dinheiro real.
  - Interação entre usuários: apenas P2P local com codinome curto (sem chat aberto, sem envio de fotos/mídia).
  - Compartilhamento de localização: Não compartilha localização com outros usuários.
- **Anúncios**: Marcar **"Sim, meu app contém anúncios"** (Google AdMob).

---

## 5. Checklist Final Antes de Subir o `.aab` (App Bundle)

- [ ] Gerar bundle assinado de release: `./gradlew bundleRelease` (`app/build/outputs/bundle/release/app-release.aab`)
- [ ] Conferir se `app/google-services.json` (Firebase) está presente no build de release
- [ ] Substituir eventuais IDs de teste/placeholder em `app/src/main/res/values/games-ids.xml` e `admob-ids.xml` pelos IDs reais de produção
- [ ] Configurar o arquivo `app-ads.txt` no domínio do desenvolvedor (para o AdMob)
- [ ] Publicar `store/play_store/privacy_policy.html` (ex.: GitHub Pages) e inserir o link no Play Console
- [ ] Configurar os 4 Placares e importar `GooglePlayGames/achievements_google_play/conquistas.zip` no Play Games Services
- [ ] Fazer upload do vídeo no YouTube e preencher a Ficha da Loja com os arquivos de `store/play_store/`
