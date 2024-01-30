## Passive Reconnaissance
Passive Reconnaissance involves gathering information on an organization or target without interacting with the target directly. In this weeks lab we used a tool known as `theHarvester`, which could scrap information based off an organizations domain. As well as the site `Netcraft.com` to learn more about the sites infrastructure. Passive Reconnaissance is usually the first stage in ethical hacking before planning out your attack plan.

## Tool Usage
### [theHarvester](https://www.kali.org/tools/theharvester/)
`-d <yourorganization> -b all`

Link to output file with the full command at the top: [Generator.txt](https://github.com/seabar24/SEC-335/blob/Home/Generator.txt)

Example Output for target `generatorvt.com`:

![image](https://github.com/seabar24/SEC-335/assets/71162295/11fac8b9-7b71-4d5d-9260-7962158c14ad)

### [NetCraft](https://sitereport.netcraft.com/)
This will scrape even more information about the site you looked at with `theHarvester`.

Example Output of target `generatorvt.com`:

![image](https://github.com/seabar24/SEC-335/assets/71162295/17f45d76-4910-4682-9e9e-8313a51fb08a)

### [Metagoofil](https://www.kali.org/tools/metagoofil/)
This will scan for documents that are PDF files. This will extract metadata from the files to help with doing information gathering.

Here's a guide on installing and messing around with Metagoofil: [Metagoofil and Exiftool](https://github.com/seabar24/SEC-335/files/14092215/Passive.Recon_.Metagoofil.and.exiftool.SP2024.docx)

Also a link to my bash script for scanning the files and downloading them to separate .txt files: [download.bash](https://github.com/seabar24/SEC-335/blob/Home/download.bash)
## Reflection 

I found learning about passive reconnaissance to be quite interesting and a refreshing look at IT Security. Learning the methods of how it happens and what can be found is quite frightening but intriguing to try and figure out ways to maybe prevent against these. Learning this much already at the start has me excited for everything else to come along with Ethical Hacking.