On this page you will find instructions for the Broadcast biblios tool.

# Settings

Interfaces and users can be configured from the plugin settings.

## Adding an Interface
There are two types of interfaces in the Broadcast biblios tool: import or export. There can be made exports and imports between Kohas and export with Finnish Melinda and Vaari.

### Import Interface
![Screenshot 2024-05-08 at 12-11-48 Koha-Suomi - Record Transfer - Settings](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/assets/1818117/e76d66aa-0526-4904-ae26-625dc0c54f5d)
### Export Interface
![Screenshot 2024-05-08 at 12-15-52 Koha-Suomi - Record Transfer - Settings](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/assets/1818117/c9b4b40b-be96-4931-b315-2c8187ddd41f)

## Adding Users
Users require an interface, so an interface must be defined first. Authentication between Koha to Koha is made with OAUTH2, so create API keys and add them to settings.

### Import User
This user is added to the interface setting "Default import user". Get the user credentials from external Koha.
![Screenshot 2024-05-08 at 12-19-52 Koha-Suomi - Record Transfer - Settings](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/assets/1818117/9fb940d0-7ead-4ced-adf1-89b9962ec9a3)

### Export User
Create users for every exporting interface. Create credentials to local Koha and to external.
![Screenshot 2024-05-08 at 12-20-14 Koha-Suomi - Record Transfer - Settings](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/assets/1818117/8693765f-4cd6-4508-9b9f-c9491538b364)

# Activating Records for Import
Records are mainly activated for import via a cron job, set_active_records.pl. Activation can also be done manually from the record view, and an active record shows a green link icon.

![Screenshot 2024-05-08 at 12-42-31 Details for Hurricane  › Catalog › Koha](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/assets/1818117/f1a174b8-74d3-4c7e-88dd-310c9f3d67bf)

![Screenshot 2024-05-08 at 12-43-11 Details for I never said 4ever _ › Catalog › Koha](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/assets/1818117/4df5afab-d94c-4cb1-b4fb-476b21a21b9a)

# Manual Export and Import
Records are exported and imported from the "Export/Import" menu visible in the record view. First, select the interface, then search for the corresponding record from the interface. Import interface is only for importing. If the interface is export type then you can import and export.

![Screenshot 2024-05-08 at 12-45-54 Details for I never said 4ever _ › Catalog › Koha](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/assets/1818117/e4a9966e-209f-4afd-a85a-2b654585d29b)

Record exports and imports are shown on the Events tab.
![Screenshot 2024-05-08 at 12-46-56 Details for Next first 50 songs you should play on bass  › Catalog › Koha](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/assets/1818117/7591ad70-5bef-4ad1-a291-d7f677b7fe10)

# Report View
The plugin's report view shows all exports and imports.

![Screenshot 2024-05-08 at 12-57-56 Koha-Suomi - Record Transfer](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/assets/1818117/6cef755d-1a13-4506-9f57-532187841113)

![Screenshot 2024-05-08 at 13-08-21 Koha-Suomi - Record Transfer](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/assets/1818117/fe78c992-536a-49a2-b761-a5383112ad2e)

Transferable records can be examined in more detail with the </>-icon.

![Screenshot 2024-05-08 at 12-58-10 Koha-Suomi - Record Transfer](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/assets/1818117/1269cfdf-a3aa-4787-ae69-082dba68fb47)

New component parts are transfered alone, otherwise they are shown with the host.

![Screenshot 2024-05-08 at 13-00-29 Koha-Suomi - Record Transfer](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/assets/1818117/fd6923b7-c9ec-4a17-a691-f8e7751d6259)

The activation value can be checked and changed from its own tab.

![Screenshot 2024-05-08 at 13-02-24 Koha-Suomi - Record Transfer](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/assets/1818117/be147f8f-0ea8-4eb8-b2c7-149db75c2384)

## Record Version Control
Records can be reverted to a previous version via the change log.
![Screenshot 2024-05-13 at 10-07-42 Results › Log viewer › Tools › Koha](https://github.com/KohaSuomi/koha-plugin-broadcast-biblios/assets/1818117/0fe92545-2ee4-41a2-92ea-58756f548a94)

