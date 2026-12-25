<div align="center">

# 📦 Formatou? Pronto!

### Seus programas de volta em um clique

Formatou o PC e bateu aquela preguiça de baixar tudo de novo, um por um?
Marque o que você quer, aperte **Instalar selecionados** e pronto: ele baixa e instala
tudo de uma vez, **sempre das fontes oficiais** de cada programa. Se quiser tudo de
uma vez, o botão **Instalar tudo** instala os 112 programas.

![Versão](https://img.shields.io/github/v/release/GabrielMichell/Formatou-Pronto?label=vers%C3%A3o&color=0EA5B7)
![Downloads](https://img.shields.io/github/downloads/GabrielMichell/Formatou-Pronto/total?label=downloads&color=0EA5B7)
![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-blue)

**[⬇️ Baixar o Formatou? Pronto! para Windows](https://github.com/GabrielMichell/Formatou-Pronto/releases/latest)**

Windows 10/11 64 bits · não precisa instalar nada, é só abrir · feito por [Gabriel Michel](https://github.com/GabrielMichell)

</div>

![Tela inicial do Formatou? Pronto!](screenshots/01-inicio.png)

## Como funciona

1. **Escolha os programas** — são **112 programas conhecidos e confiáveis** em 14 categorias (navegadores, jogos, conversa, música e vídeo, trabalho, ferramentas e muito mais), cada um com sua logo de verdade.
2. Ou comece por um **perfil pronto**: Básico, Gamer, Trabalho, Estudos, Edição de vídeo e Arquitetura e 3D — e pode **combinar vários** de uma vez.
3. Aperte **Instalar selecionados** (só os marcados) ou **Instalar tudo** (os 112 programas) e acompanhe: ele mostra o programa da vez, o progresso e a fila, em linguagem simples.
4. Ele **pula o que você já tem**, avisa se faltar internet ou espaço, e só pede para reiniciar **no final**, se algum programa precisar.

![Perfis combinados: Gamer + Edição de vídeo, 35 programas marcados](screenshots/02-perfis.png)

## O que ele tem de bom

- ✅ **Só fontes oficiais** — baixa pelo winget (ferramenta oficial do Windows) e pela Loja da Microsoft. Nada de crack, nada de site estranho, nada de "driver booster".
- 🎛️ **Detecta sua placa de vídeo** e sugere o app certo (NVIDIA, AMD ou Intel) só se ela for compatível.
- 💾 **Salve sua lista** antes de formatar e abra depois: ele reinstala tudo igualzinho.
- 🔍 **Busca rápida** por nome ou tipo de programa (experimente "pdf" ou "jogo").
- 🔄 **Atualiza sozinho**: ao abrir, ele confere se saiu versão nova aqui no GitHub, avisa e pergunta — se você aceitar, baixa, troca e reabre já atualizado, sem perder sua lista.
- 🏷️ Programas pagos, que pedem conta ou pesados vêm com **aviso**, para você saber antes de marcar.

## Perguntas rápidas

**Ele instala programas pagos de graça?**
Não. Programas pagos ou com conta (Office, Spotify, Steam...) são instalados normalmente, mas você entra com a sua conta/licença depois, como sempre.

**Ele traz meus arquivos e configurações de volta?**
Não — ele cuida dos **programas**. Seus arquivos continuam sendo responsabilidade do seu backup.

**Preciso instalar o Formatou? Pronto!?**
Não. É um arquivo só: baixe, abra e use. Perfeito para deixar num pendrive junto do instalador do Windows.

## Para desenvolvedores

Feito em **C#/.NET 8 (WinForms)**, arquivo único autocontido para Windows 64 bits.
O catálogo de programas fica em `src/PcPronto/catalogo.json` e as instalações usam
`winget install` com os IDs oficiais de cada programa.

## Licença

[MIT](LICENSE) — feito por **Gabriel Michel** ([@GabrielMichell](https://github.com/GabrielMichell)).
