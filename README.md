# manualmode: let Claude Code use your real mouse and keyboard

A skill for [Claude Code](https://claude.com/claude-code) that lets Claude operate your Windows PC like a person: it clicks, types and switches windows with your real mouse and keyboard, through `pyautogui`.

*Português mais abaixo.*

## What it is for

Tasks that only work by clicking in a real window:

- desktop apps with no API;
- a site you are already logged into in your own browser (WhatsApp Web, a store dashboard, etc.);
- visually checking something you are building.

If the job can be done with code, an API or an automated browser (Playwright), use that instead. The skill itself tells Claude to use `manualmode` only when you ask for it.

## How it works

1. **A screenshot at every step.** After each click or keystroke, Claude takes a screenshot, looks at it, and only then decides the next step. It never chains clicks blindly.
2. **Finds the window by title** with `pygetwindow` and checks with `GetForegroundWindow()` that it really is in front.
3. **Recovers focus.** If you click something else mid-task, Claude notices and brings the right window back before continuing. If it cannot, it stops and tells you instead of clicking in the wrong window.
4. **Pastes instead of typing** text with accents or emoji (through the clipboard), because `typewrite` drops those characters.
5. **Warns before starting** ("I'm going to use your mouse and keyboard, please don't use the PC") and deletes its temporary files at the end.

## Safety

- Claude controls your real mouse and keyboard. Stay nearby and don't use the PC while it works.
- The skill forbids typing passwords, PINs, 2FA codes or payment data: those steps come back to you.
- `pyautogui` has an emergency brake: move the mouse to the top-left corner of the screen to abort.
- Actions that send something (a message, a form, a purchase) still go through Claude Code's own confirmation rules.

## Install

Requirements: Windows, Claude Code and Python 3.

```powershell
pip install pyautogui pygetwindow "pyscreeze==0.1.28"
```

`pyscreeze==0.1.28` works around a compatibility bug between some versions of `pyautogui` and `pyscreeze`.

Copy the `manualmode` folder from this repository into Claude Code's skills folder:

```powershell
git clone https://github.com/renaninacio040708-pixel/claude-skill-manualmode.git
Copy-Item -Recurse .\claude-skill-manualmode\manualmode "$env:USERPROFILE\.claude\skills\manualmode"
```

Start a new Claude Code session and type `/manualmode`, or ask for something like "use my PC and open WhatsApp Web in Edge".

## Example

> /manualmode open WhatsApp Web in Edge, find the contact "Alex" and send "be there in 10 min"

Claude focuses the Edge window, searches for the contact, checks there is exactly one with that name, pastes the message, takes a screenshot to check it, and sends it.

---

## Português

Skill para o Claude Code que deixa o Claude operar o seu PC com Windows usando o mouse e o teclado de verdade (`pyautogui`). Ele tira um screenshot a cada passo, traz a janela certa de volta se você clicar em outra coisa, cola textos com acento pela área de transferência e nunca digita senha nem código 2FA.

Instalação:

```powershell
pip install pyautogui pygetwindow "pyscreeze==0.1.28"
git clone https://github.com/renaninacio040708-pixel/claude-skill-manualmode.git
Copy-Item -Recurse .\claude-skill-manualmode\manualmode "$env:USERPROFILE\.claude\skills\manualmode"
```

Depois abra uma sessão nova do Claude Code e use `/manualmode`. Para interromper a qualquer momento, jogue o mouse no canto superior esquerdo da tela.

## License

MIT. See [LICENSE](LICENSE).
