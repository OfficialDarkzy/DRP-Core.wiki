## Main DRP-Core Installation

Have a standard working FXServer, with the latest **cfx-server-data** and server **artifacts**

Download the DRP_Core framework and install it based on the below information and install DRP_ID from my Github also, but these are just drag and drop resources that need an SQL import

In your resource folder you have from making an FXServer please put drp_core in the main resource folder

 Open your resources folder, go to [gamemodes] then [maps] open "fivem-map-skater" go into fxmanifest then change `resource_type 'map' { gameTypes = { ['basic_gamemode'] = true } }` to `resource_type 'map' { gameTypes = { ['drp_core'] = true } }`

Open server.cfg and then comment ensure fivem so it will look like this #ensure fivem

Database Installation

To Install the Database in the Git repo then move the DatabaseAPI & externalsql files into your resource main folder

Then open the config file in DatabaseAPI folder (JavaScript) and ExternalSQL folder (LUA)

Edit The Config Accordingly here is what it will look like http://prntscr.com/ns3p54 and http://prntscr.com/ns3pdf YOU NEED TO HAVE THE SECRETS IN BOTH EXTERNALSQL and DATABASEAPI THE SAME, THIS ALLOWS THEM TO COMMUNICATE WITH EACHOTHER

Import the relevant Database Dump into your Database Tool of choice (I use HeidiSQL) to load all the tables required

Load The Server Up With XAMPP OR MAMP open for your local SQL server etc. (I use Xampp)

Server.cfg Installation
`
ensure DatabaseAPI
ensure externalsql
ensure drp_core
ensure drp_id
ensure drp_bank
ensure drp_clothing
ensure drp_death
ensure drp_medical
ensure drp_garages`

This is a perfect example below, made by myself :D (Please bare in mind you will not see all these resources, that is because some of these are my own personal custom ones, which are not open to the public yet) http://prntscr.com/ns3kwl