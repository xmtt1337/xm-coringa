# XM Coringa

Coringa pixel art que vive em cima da barra de tarefas do Windows: anda, gargalha, atira,
arremessa cartas que cravam na borda da tela, joga bomba, aciona detonador, solta gas do riso.
Um arquivo so (`coringa.exe`), sem GIF nem pasta junto. Windows 10/11 64 bits.

## Instalar (PowerShell)

```powershell
$ProgressPreference='SilentlyContinue'; $d="$env:LOCALAPPDATA\XM Coringa"; Stop-Process -Name coringa -ErrorAction SilentlyContinue; New-Item -ItemType Directory -Force $d | Out-Null; Invoke-WebRequest "https://github.com/xmtt1337/xm-coringa/releases/latest/download/coringa.exe" -OutFile "$d\coringa.exe"; Start-Process "$d\coringa.exe"
```

Rodar de novo o mesmo comando atualiza para a versao mais recente.

## Usar

- Clique: ele reage. Arrastar: pega ele (da pra arremessar).
- Clique direito nele ou no icone perto do relogio: todas as acoes, tamanho, atravessar cliques,
  iniciar com o Windows e sair.
