* Open the path of executable file, type powershell in the addess bar (alt+d for focus).
* Installing git -  
    1. Check the available arguments - .\Git-2.16.2-64-bit.exe /help 
    2. Install in custom directory with logs in temp folder without install wizard -  .\Git-2.16.2-64-bit.exe /dir="D:\test" /log /verysilent

* Powershell script as below

Write-Host `r`n------------------ OneClick Install Start -----------`r`n

Write-Host Reading config file to check the softwares to be installed `r`n

<#Get-Content -Raw -Path  $PSScriptRoot\config.json | ConvertFrom-Json#>

$json = Get-Content -Raw -Path  $PSScriptRoot\config.json | ConvertFrom-Json


foreach($ins in $json.Installables)
{
    $path = $json.InstallationRootPath
    Write-Host ----------------------- $ins.Name installation Start ------------------------------
    
    if($ins.InstallationPath -ne "")
    {
        $path=$ins.InstallationPath
    }
    $path= Join-Path -Path $path -ChildPath $ins.Name

    Write-Host Installing $ins.name in Path $path

    if( -Not (Test-Path -Path $path ) )
    {
        New-Item -ItemType directory -Path $path
    }

    $fileExt = [IO.Path]::GetExtension($ins.FileName)

    if($fileExt -eq ".exe")
    {
        
     & $PSScriptRoot\SetupFiles\$($ins.FileName) /dir=$($path) /log /verysilent
    }
    elseif ($fileExt -eq ".msi")
    {

     & $PSScriptRoot\SetupFiles\$($ins.FileName) targetdir=$($path)  /quiet
    }


    
  


    <#Write-Host ----------------------- $ins.Name installation End ------------------------------#>

}

<#$name = $json.Installables[0].Name
$fileName =
$installationPath = $json.Installables[0].InstallationPath

write-host $name , $installationPath

#>




