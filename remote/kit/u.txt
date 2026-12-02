# Nuri Remote full uninstall (OA Rental) - ASCII only so it works via irm | iex
$ErrorActionPreference = "SilentlyContinue"
$name = (-join([char[]]@(0xB204,0xB9AC,0xC6D0,0xACA9)))
$url = "https://nuri.sindoida.co.kr/remote/kit/u.txt"
$isAdmin = ([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)

if (-not $global:nuriYes) {
    $a = Read-Host (-join([char[]]@(0xC774,0x0020,0x0050,0x0043,0xC5D0,0xC11C,0x0020,0xB204,0xB9AC,0xC6D0,0xACA9,0x0028,0x0052,0x0075,0x0073,0x0074,0x0044,0x0065,0x0073,0x006B,0x0029,0xC744,0x0020,0xC644,0xC804,0xD788,0x0020,0xC0AD,0xC81C,0xD569,0xB2C8,0xB2E4,0x002E,0x0020,0xACC4,0xC18D,0xD558,0xB824,0xBA74,0x0020,0x0059,0x0020,0xB97C,0x0020,0xC785,0xB825,0xD558,0xC138,0xC694)))
    if ($a -notmatch '^[yY]') { Write-Host (-join([char[]]@(0xCDE8,0xC18C,0xD588,0xC2B5,0xB2C8,0xB2E4,0x002E))); Start-Sleep 2; return }
}

function Remove-UserParts {
    $desk = [Environment]::GetFolderPath("Desktop")
    Remove-Item (Join-Path $desk "$name.lnk") -Force
    Remove-Item (Join-Path $desk "RustDesk.lnk") -Force
    $up = [Environment]::GetFolderPath("Programs")
    Remove-Item (Join-Path $up "$name.lnk") -Force
    Get-ChildItem $up -Recurse -Filter "RustDesk*.lnk" | Remove-Item -Force
}

function Remove-AdminParts {
    $exe = Join-Path $env:ProgramFiles "RustDesk\rustdesk.exe"
    if (Test-Path $exe) { Start-Process $exe -ArgumentList "--uninstall" -Wait; Start-Sleep 3 }
    Get-Process rustdesk | Stop-Process -Force
    Remove-Item (Join-Path $env:ProgramFiles "RustDesk") -Recurse -Force
    $cp = [Environment]::GetFolderPath("CommonPrograms")
    Remove-Item (Join-Path $cp "$name.lnk") -Force
    Get-ChildItem $cp -Recurse -Filter "RustDesk*.lnk" | Remove-Item -Force
    Remove-Item (Join-Path $cp "RustDesk") -Recurse -Force
    Remove-Item (Join-Path $env:PUBLIC "Desktop\RustDesk.lnk") -Force
    Remove-Item (Join-Path $env:ProgramData "NuriRemote") -Recurse -Force
    Remove-Item "$env:windir\ServiceProfiles\LocalService\AppData\Roaming\RustDesk" -Recurse -Force
}

Remove-UserParts
if ($isAdmin) {
    Remove-AdminParts
} else {
    Write-Host (-join([char[]]@(0xAD00,0xB9AC,0xC790,0x0020,0xD655,0xC778,0x0020,0xCC3D,0xC5D0,0xC11C,0x0020,0x005B,0xC608,0x005D,0xB97C,0x0020,0xB20C,0xB7EC,0xC8FC,0xC138,0xC694,0x002E,0x002E,0x002E))) -ForegroundColor Yellow
    $run = if ($PSCommandPath) { "& '$PSCommandPath'" } else { "[Net.ServicePointManager]::SecurityProtocol='Tls12'; irm $url | iex" }
    $cmd = "`$global:nuriYes = 1; $run"
    $b64 = [Convert]::ToBase64String([Text.Encoding]::Unicode.GetBytes($cmd))
    try { Start-Process powershell -Verb RunAs -Wait -ArgumentList "-NoProfile -ExecutionPolicy Bypass -EncodedCommand $b64" -ErrorAction Stop }
    catch { Write-Host (-join([char[]]@(0xAD00,0xB9AC,0xC790,0x0020,0xAD8C,0xD55C,0xC774,0x0020,0xC5C6,0xC5B4,0x0020,0xC0AD,0xC81C,0xD558,0xC9C0,0x0020,0xBABB,0xD588,0xC2B5,0xB2C8,0xB2E4,0x002E))) -ForegroundColor Red; Start-Sleep 5; return }
}
Remove-Item (Join-Path $env:APPDATA "RustDesk") -Recurse -Force
Write-Host (-join([char[]]@(0xB204,0xB9AC,0xC6D0,0xACA9,0x0020,0xC0AD,0xC81C,0xAC00,0x0020,0xB05D,0xB0AC,0xC2B5,0xB2C8,0xB2E4,0x002E))) -ForegroundColor Green
Start-Sleep 3
