This task was not as intuitive as I anticipated but there was some solid guides online.

to pull my A record the command was simple 
 Get-DnsServerResourceRecord -ComputerName ad01-connor -ZoneName connor.local -RRType A

but the PRT record needed a bit more setup

this is what you need to do to create a forest for it 

Add-DnsServerPrimaryZone -ComputerName "cmp name" -NetworkId "network id as well as subnet" -ReplicationScope Forest
Get-DnsServerZone -ComputerName "cmp name"



the following links helped me a ton.
 this is just Microsoft explaining it 
https://docs.microsoft.com/en-us/powershell/module/dnsserver/get-dnsserverresourcerecord?view=win10-ps
 this is more of a guide but need to have some things adjusted
https://adamtheautomator.com/powershell-dns/

with that last link once you have the lookup zone you just need to set it to pull the record type of PTR

For morehelp check in drive under Lab00 for exact commands and screen shots 

