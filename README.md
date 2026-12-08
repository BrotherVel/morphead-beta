# Morphead (beta)

Plugin gratuito de amp de guitarra para **Windows** e **Mac**: um cabeçote que vai de um som inspirado no **AC30 Top Boost** até um inspirado no **Dumble Overdrive Special**, passando por misturas dos dois, com um leitor de IR de caixa.

É um **projeto pessoal, feito por hobby**, em fase de testes entre amigos. Não tem propaganda, não pede cadastro e não custa nada.

## 📖 Manual

**[Abrir o manual do Morphead (PDF)](Manual-Morphead.pdf)**: explica, sem termos técnicos, os **3 modos** (Morph, Blend e Stereo), o que cada knob faz, a biblioteca de IRs e algumas receitas de timbre para começar.

## ⬇️ Baixar

Vá em **[Releases](../../releases/latest)** e baixe **um** destes arquivos:

| Seu computador | Arquivo | Formatos |
|---|---|---|
| Windows 10/11 (64 bits) | `Morphead-...-windows.zip` | VST3 + Standalone (.exe) |
| Mac (Apple Silicon M1–M4 ou Intel, macOS 10.13+) | `Morphead-...-mac.zip` | AU (Logic/GarageBand) + VST3 + Standalone (.app) |

Dentro de cada .zip há um **LEIA-ME.txt** com a instalação passo a passo. Também está aqui embaixo.

## 🔒 É seguro? O que esperar

O Windows e o Mac vão **desconfiar** do arquivo. Isso é esperado, e vale explicar por quê:

- **Assinar** um programa custa dinheiro: a Apple cobra US$ 99 por ano, e um certificado para Windows custa ainda mais. Este projeto é gratuito e **não tem assinatura paga**, então o sistema mostra "desenvolvedor não identificado". Isso acontece com qualquer plugin gratuito sem assinatura e **não significa vírus**.
- **O que o Morphead faz:** só processa o áudio da sua guitarra.
- **O que ele NÃO faz:**
  - não acessa a internet (o código de rede da biblioteca usada, o JUCE, é desligado na compilação);
  - não pede senha de administrador e não tem instalador;
  - não roda nada em segundo plano.
- **Onde ele grava arquivos:** em uma pasta só, a dos IRs que você mesmo adicionar (`~/Library/Morphead/IRs` no Mac, `%APPDATA%\Morphead\IRs` no Windows).
- **De onde vêm os arquivos:** são compilados automaticamente pelos computadores do próprio GitHub (GitHub Actions), que também validam o plugin com o [pluginval](https://github.com/Tracktion/pluginval) e, no Mac, com o `auval` da Apple.
- **Conferir o download:** cada versão traz o código **SHA-256** de cada .zip. Para conferir:
  - Mac: `shasum -a 256 Morphead-...-mac.zip`
  - Windows (PowerShell): `Get-FileHash Morphead-...-windows.zip`
  - O resultado tem que ser igual ao publicado na página da versão.
- **Quer checar por conta própria?** Envie o .zip para o [VirusTotal](https://www.virustotal.com), que analisa com dezenas de antivírus.

## 🍎 Instalar no Mac (resumo)

O Mac bloqueia plugins sem assinatura com a mensagem *"está danificado e não pode ser aberto"*. **Não está danificado:** é só a marca de "baixado da internet". Para liberar:

1. Descompacte o .zip (dois cliques). Vai aparecer a pasta `Morphead-mac`.
2. Abra o **Terminal**, digite `cd ` (com espaço no fim), **arraste a pasta `Morphead-mac`** para a janela do Terminal e aperte Enter.
3. Cole o bloco abaixo e aperte Enter:

```sh
xattr -dr com.apple.quarantine .
mkdir -p ~/Library/Audio/Plug-Ins/Components ~/Library/Audio/Plug-Ins/VST3
cp -R Morphead.component ~/Library/Audio/Plug-Ins/Components/
cp -R Morphead.vst3 ~/Library/Audio/Plug-Ins/VST3/
killall -9 AudioComponentRegistrar 2>/dev/null; echo "Morphead instalado"
```

O que cada linha faz:

| Comando | O que faz |
|---|---|
| `xattr -dr com.apple.quarantine .` | Tira a marca de "baixado da internet" **só dos arquivos desta pasta**. Não muda nenhuma configuração de segurança do Mac. |
| `mkdir -p ...` | Cria as pastas padrão de plugins do seu usuário, se ainda não existirem. |
| `cp -R ...` | Copia o plugin para essas pastas. |
| `killall -9 AudioComponentRegistrar` | Faz o Mac reler a lista de plugins AU, para o Logic encontrar o novo. |

4. Na DAW: no **Logic/GarageBand**, o plugin aparece em *Audio Units → Pessoal → Morphead*. No **Reaper/Ableton**, faça o re-scan de VST3.

**Desinstalar:**

```sh
rm -rf ~/Library/Audio/Plug-Ins/Components/Morphead.component ~/Library/Audio/Plug-Ins/VST3/Morphead.vst3 ~/Library/Morphead
```

## 🪟 Instalar no Windows (resumo)

1. Antes de descompactar: clique com o botão direito no .zip → *Propriedades* → marque **Desbloquear** → OK.
2. Descompacte e copie a pasta `Morphead.vst3` para `C:\Program Files\Common Files\VST3\`.
3. Faça o re-scan de plugins na DAW e procure por **Morphead**.

Se o Windows 11 mostrar *"Uma política de Controle de Aplicativo bloqueou este arquivo"*: é o Smart App Control, que só aceita programas com assinatura paga. Avise quem te passou o link.

## 💬 Feedback

Encontrou um problema ou tem uma opinião sobre o som? Mande para quem te passou o link: o sistema (Windows/Mac e a versão), a DAW e o que aconteceu.

---

*Os nomes AC30, Vox e Dumble pertencem aos seus donos e aparecem aqui só como referência de timbre. O Morphead não tem nenhuma ligação com essas marcas.*
