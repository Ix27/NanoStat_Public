# Política de Privacidade do NanoStat

**Última atualização: 6 de dezembro de 2026**

Esta política explica quais dados o aplicativo **NanoStat** (Android, Windows, Linux e macOS; pacote Android `com.nanostat.monitor`) coleta, por que, com quem os compartilha e como você pode controlá-los. Ela se aplica a todas as versões do app distribuídas pela Google Play e por este repositório.

*An English version is available [below](#privacy-policy-english).*

## 1. Resumo

- O NanoStat **não pede cadastro** e não coleta nome, e-mail, telefone, contatos, fotos, localização precisa nem arquivos pessoais.
- As leituras de hardware (processador, memória, bateria, sensores, armazenamento, rede etc.) são processadas **no próprio aparelho** e não saem dele, exceto quando você mesmo configura o monitoramento de outras máquinas ou alertas pelo Telegram (seção 4).
- O app envia **estatísticas de uso anônimas e relatórios de falha** (Google Analytics/Firebase). Você pode desativá-las a qualquer momento.
- A versão Android exibe **anúncios** (Google AdMob), que podem usar o identificador de publicidade do aparelho, conforme o seu consentimento.
- **Não vendemos** dados pessoais.

## 2. Dados processados apenas no aparelho

Para mostrar as informações do dispositivo, o NanoStat lê dados técnicos do sistema: modelo, fabricante, versão do sistema, processador, memória, armazenamento, tela, câmeras (apenas características técnicas, sem acesso a imagens), bateria, sensores, recursos de hardware, DRM (Widevine), conexão Wi-Fi e operadora de telefonia. Esses dados ficam no aparelho.

As configurações do app e os resultados da aba **Testes** são guardados localmente e apagados quando você desinstala o app ou limpa os dados dele.

## 3. Estatísticas de uso, falhas e anúncios

### 3.1 Estatísticas de uso e relatórios de falha

Para entender quais recursos são usados e corrigir erros, o NanoStat envia ao Google:

- um identificador aleatório da instalação (não ligado à sua identidade);
- versão do app, sistema operacional, modelo do aparelho e idioma;
- telas abertas e ações no app (por exemplo, abrir um cartão ou um teste de hardware);
- relatórios de falha (informações técnicas do erro e do aparelho no momento da falha).

No Android, isso é feito pelo **Firebase Analytics** e pelo **Firebase Crashlytics**; no Windows, Linux e macOS, pelo **Google Analytics 4**. Na primeira abertura o app avisa sobre esse envio, e você pode desativá-lo a qualquer momento em **Configurações → Privacidade**.

### 3.2 Anúncios (somente Android)

A versão Android exibe um banner do **Google AdMob**. Para isso, o Google pode coletar o **identificador de publicidade** do aparelho, o endereço IP e informações técnicas do aparelho, para entregar, medir e (com o seu consentimento) personalizar anúncios. Onde a lei exige (por exemplo, no Espaço Econômico Europeu e no Reino Unido), o app pede o seu consentimento antes de exibir anúncios personalizados. Você pode redefinir ou excluir o identificador de publicidade nas configurações do Android (**Configurações → Google → Anúncios** ou **Privacidade → Anúncios**).

O Google trata esses dados conforme a própria política: [Política de Privacidade do Google](https://policies.google.com/privacy) e [Como o Google usa dados de apps parceiros](https://policies.google.com/technologies/partner-sites).

## 4. Recursos que você ativa

- **Monitoramento de outras máquinas:** quando você adiciona um computador na aba **Servidores**, o app se conecta ao agente do NanoStat nessa máquina, pela sua rede ou pelo endereço que você informar, para ler as informações de hardware dela. Os dados trafegam apenas entre os seus dispositivos, autenticados por um código de acesso, e não passam por servidores nossos.
- **Alertas pelo Telegram:** se você configurar um bot do Telegram, os alertas (por exemplo, temperatura alta) são enviados ao Telegram com o token e o chat que você informou, e passam a seguir a [política de privacidade do Telegram](https://telegram.org/privacy).
- **Verificação de atualizações:** o app consulta o GitHub para saber se há uma versão nova. Nessa consulta, o GitHub recebe dados técnicos normais de conexão, como o endereço IP ([política do GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement)).

## 5. Permissões do Android

| Permissão | Para que serve |
|---|---|
| Internet e estado da rede / Wi-Fi | Mostrar informações da conexão, monitorar outras máquinas, verificar atualizações, estatísticas e anúncios |
| Rede local e multicast | Encontrar outras máquinas com o NanoStat na sua rede |
| Notificações e serviço em primeiro plano | Avisos de alerta e monitoramento contínuo, quando ativados por você |
| Vibração | Teste do motor de vibração na aba Testes |
| Armazenamento (Acesso a todos os arquivos no Android 11+) | Aba Limpeza, só quando você permite: limpar o cache de todos os apps, miniaturas e downloads incompletos. O app apaga apenas pastas de cache e arquivos temporários; nada é lido para outros fins nem sai do aparelho |
| Limpar cache dos apps (Android 5) | Aba Limpeza: pedir ao sistema que limpe o cache de todos os apps |
| Consulta de apps gerenciadores de root | Card “Root” da aba Limpeza: verificar se Magisk, KernelSU e similares estão instalados (a lista fica no aparelho) |

O teste de lanterna usa o flash da câmera apenas para acender a luz; o app **não** tira fotos nem grava vídeo.

## 6. Compartilhamento

Os dados descritos na seção 3 são compartilhados apenas com o **Google** (Firebase, Google Analytics e AdMob), que atua como prestador de serviço e segue os próprios termos. Não vendemos nem alugamos dados a terceiros. Podemos divulgar informações se a lei exigir.

## 7. Retenção e exclusão

- Dados guardados no aparelho: apagados ao desinstalar o app ou limpar os dados dele.
- Estatísticas de uso: mantidas pelo Google Analytics por até 14 meses e depois excluídas automaticamente.
- Relatórios de falha: mantidos pelo Firebase Crashlytics por até 90 dias.

Como não coletamos dados que identifiquem você, normalmente não conseguimos localizar os seus registros. Mesmo assim, você pode pedir a exclusão pelo contato da seção 11, e para impedir novos envios basta desativar as estatísticas em **Configurações → Privacidade** ou desinstalar o app.

## 8. Segurança

Os envios ao Google e ao GitHub usam conexão criptografada (HTTPS). A comunicação com os agentes exige um código de acesso gerado pelo app.

## 9. Crianças

O NanoStat não é direcionado a menores de 13 anos e não coleta intencionalmente dados de crianças.

## 10. Seus direitos (LGPD e outras leis)

Conforme a Lei Geral de Proteção de Dados (Lei nº 13.709/2018) e leis equivalentes, você pode pedir confirmação, acesso, correção, anonimização, portabilidade ou exclusão dos seus dados, e pode revogar o consentimento a qualquer momento (em **Configurações → Privacidade**, ou no aviso de anúncios do Android).

## 11. Alterações e contato

Esta política pode ser atualizada; a data no topo indica a versão em vigor, e mudanças relevantes serão avisadas no app ou nesta página.

Dúvidas ou pedidos sobre privacidade: abra uma solicitação em <https://github.com/Ix27/NanoStat_Public/issues>.

---

<a id="privacy-policy-english"></a>

# NanoStat Privacy Policy (English)

**Last updated: December 6, 2026**

This policy explains what data the **NanoStat** app (Android, Windows, Linux and macOS; Android package `com.nanostat.monitor`) collects, why, who it is shared with, and how you can control it.

**Summary**

- No account is required. We do not collect your name, email, phone number, contacts, photos, precise location or personal files.
- Hardware readings (CPU, memory, battery, sensors, storage, network, etc.) are processed **on your device** and stay there, unless you set up monitoring of other machines or Telegram alerts yourself.
- The app sends **anonymous usage statistics and crash reports** (Google Analytics / Firebase Analytics / Firebase Crashlytics). These include a random installation ID, app version, OS, device model, language, screens opened, in-app actions and technical crash details. You can turn this off at any time under **Settings → Privacy**.
- The Android version shows **ads** (Google AdMob). Google may collect the device's **advertising ID**, IP address and technical information to serve, measure and, with your consent, personalize ads. Where required (e.g. EEA/UK), consent is requested first. You can reset or delete your advertising ID in Android settings. See the [Google Privacy Policy](https://policies.google.com/privacy).
- **Other machines:** when you add a computer in the **Servers** tab, the app connects directly to the NanoStat agent on it, authenticated by an access code. No data goes through our servers.
- **Telegram alerts** (optional) are sent to Telegram using the bot token and chat you provide.
- **Update checks** contact GitHub, which receives standard connection data such as your IP address.
- **Android permissions:** internet and network/Wi-Fi state (connection info, remote monitoring, updates, analytics, ads); local network and multicast (finding other machines); notifications and foreground service (alerts and continuous monitoring, when enabled); vibration (vibration test); storage / all files access on Android 11+ (Cleanup tab, only if you allow it: clearing the cache of all apps, thumbnails and incomplete downloads; only cache folders and temporary files are deleted and nothing leaves the device); clear app cache on Android 5 (asking the system to clear all apps' cache); visibility of root manager apps such as Magisk or KernelSU (the Root card, checked on the device only). The flashlight test only turns on the camera flash; the app never takes photos or records video.
- **Sharing:** data is shared only with Google (Firebase, Google Analytics, AdMob) as a service provider. We do not sell or rent personal data.
- **Retention:** local data is deleted when you uninstall the app or clear its data; analytics data is kept for up to 14 months; crash reports for up to 90 days.
- **Security:** transfers use encrypted connections (HTTPS).
- **Children:** the app is not directed to children under 13.
- **Your rights:** depending on your location (e.g. Brazil's LGPD, the EU GDPR), you may request access, correction or deletion of your data and withdraw consent at any time.
- **Contact:** <https://github.com/Ix27/NanoStat_Public/issues>
