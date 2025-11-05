On this page you will find instructions for the Broadcast biblios tool.

# Settings

Interfaces and users can be configured from the plugin settings.

## Adding an Interface
There are two types of interfaces in the Broadcast biblios tool: import or export. There can be made exports and imports between Kohas and export with Finnish Melinda and Vaari.

### Import Interface
<img width="955" height="955" alt="image" src="https://github.com/user-attachments/assets/59ebef6f-7d0d-4031-9c4d-8e1506c7e7d1" />

### Export Interface
<img width="937" height="1081" alt="image" src="https://github.com/user-attachments/assets/737d3e13-4e1a-4e09-a74b-c0544e24ee48" />

## Adding Users
Users require an interface, so an interface must be defined first. Authentication between Koha to Koha is made with OAUTH2, so create API keys and add them to settings.

<img width="954" height="851" alt="image" src="https://github.com/user-attachments/assets/48993968-c63a-4d5f-a788-e7da5789597f" />

### Import User
This user is added to the interface setting "Default import user". Get the user credentials from external Koha.

### Export User
Create users for every exporting interface. Create credentials to local Koha and to external.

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

