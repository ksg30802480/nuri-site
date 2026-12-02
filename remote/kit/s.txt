# Nuri Remote shortcut (OA Rental) - ASCII only so it works via irm | iex
$ErrorActionPreference = "Stop"
$name = (-join([char[]]@(0xB204,0xB9AC,0xC6D0,0xACA9)))
$exe = Join-Path $env:ProgramFiles "RustDesk\rustdesk.exe"
if (-not (Test-Path $exe)) { Write-Host (-join([char[]]@(0x0052,0x0075,0x0073,0x0074,0x0044,0x0065,0x0073,0x006B,0xAC00,0x0020,0xC124,0xCE58,0xB418,0xC5B4,0x0020,0xC788,0xC9C0,0x0020,0xC54A,0xC2B5,0xB2C8,0xB2E4,0x002E,0x0020,0xBA3C,0xC800,0x0020,0x005B,0xC124,0xCE58,0xD558,0xAE30,0x005D,0xB85C,0x0020,0xC124,0xCE58,0xD574,0x0020,0xC8FC,0xC138,0xC694,0x002E))) -ForegroundColor Yellow; Start-Sleep 5; return }
$dir = Join-Path $env:ProgramData "NuriRemote"
New-Item -ItemType Directory -Force -Path $dir | Out-Null
$ico = Join-Path $dir "nuri_remote.ico"
$local = if ($PSScriptRoot) { Join-Path $PSScriptRoot "nuri_remote.ico" } else { "" }
try {
    if ($local -and (Test-Path $local)) { Copy-Item -Force $local $ico }
    else {
        [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
        Invoke-WebRequest -UseBasicParsing "https://nuri.sindoida.co.kr/remote/kit/nuri_remote.ico" -OutFile $ico
    }
    $iconLoc = "$ico,0"
} catch { $iconLoc = "$exe,0" }
$desk = [Environment]::GetFolderPath("Desktop")
$ws = New-Object -ComObject WScript.Shell
$lnk = $ws.CreateShortcut((Join-Path $desk "$name.lnk"))
$lnk.TargetPath = $exe
$lnk.WorkingDirectory = Split-Path $exe
$lnk.IconLocation = $iconLoc
$lnk.Description = (-join([char[]]@(0xB204,0xB9AC,0xC6D0,0xACA9,0x0020,0xC6D0,0xACA9,0xC9C0,0xC6D0,0x0020,0x0028,0x004F,0x0041,0xB80C,0xD0C8,0xAD00,0xB9AC,0x0020,0x0030,0x0033,0x0031,0x002D,0x0034,0x0033,0x0033,0x002D,0x0032,0x0034,0x0038,0x0030,0x0029)))
$lnk.Save()
$userLnk = Join-Path $desk "RustDesk.lnk"
if (Test-Path $userLnk) { try { Remove-Item $userLnk -Force } catch { } }
$pubLnk = Join-Path $env:PUBLIC "Desktop\RustDesk.lnk"
if (Test-Path $pubLnk) {
    try { Remove-Item $pubLnk -Force }
    catch {
        # All-users desktop needs admin: ask UAC once just for this delete
        try { Start-Process powershell -Verb RunAs -WindowStyle Hidden -ArgumentList "-NoProfile -Command Remove-Item -Force -LiteralPath '$pubLnk'" } catch { }
    }
}
Write-Host (-join([char[]]@(0xBC14,0xD0D5,0xD654,0xBA74,0xC5D0,0x0020,0x0027,0xB204,0xB9AC,0xC6D0,0xACA9,0x0027,0x0020,0xC544,0xC774,0xCF58,0xC744,0x0020,0xB9CC,0xB4E4,0xC5C8,0xC2B5,0xB2C8,0xB2E4,0x002E))) -ForegroundColor Green
Start-Sleep 3
