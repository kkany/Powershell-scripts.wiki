$servers = Get-Content "\\frcch1metv000b\d$\scripts\test\test_kka\Search_file\server.txt"
$folder ="\\av-parsvmfile02\APPS\OFAC$"
$files = "*PRIMEAP_FR_DN*"
$files2 = "*TLMK_Prevoyance_METLIFE_souscriptions*"
  
#ForEach ($server in $Servers ){
#Write-Host "Processing $Server"

 $File = Get-ChildItem -path $folder -Recurse | Where {$_.Name -like $files} #| Where-Object {$_.LastWriteTime -ge $CompareDate -and $_.LastWriteTime -le $today}
  write-host $File

 $File| Compress-Archive -DestinationPath \\frcch1metv000b\d$\scripts\test\test_kka\Search_file\"extract_file"  

 $GetCount = Get-ChildItem  -path $folder - | Where {$_.Name -like $files}| Measure-Object | %{$_.Count} 
 write-host  $GetCount


If($GetCount -gt 1) {
	 write-host "the file existe "

}else{
      write-host "le fichier n'existe pas "
       Write-Error -Message "Warning" -ErrorAction Stop }
