Prometheus can be used to import and convert tags from the Halo 2 MCC editing kit to Xbox format. Currently Prometheus is only compatible with the October 2021 version of the Halo 2 MCC HEK. Tag files created with newer versions of the Halo 2 MCC HEK are most likely compatible with the 2021 version of the HEK, and thus Prometheus, but I have not thoroughly tested this myself. For instructions on how to download the October 2021 version of the Halo 2 MCC HEK see [Configuring MCC Support](Configuring-Halo-2-MCC-Support).

# Importing Tags
Prometheus supports importing most of the tag types the HEK supports with a few exceptions. The following tag types cannot be imported into Prometheus:
- shader_template
- shader_pass
- vertex_shader

Not all tag types have been tested for import so you may encounter issues with any tag types that haven't been tested yet. Additionally, some tag types require additional conversion logic during import and may not function in-game as expected even if they are imported successfully. Any issues encountered with imported tags should be reported so I can attempt to add and refine the import process.

> [!NOTE] 
> Right now all tags must be imported via a scenario tag, so if you only want to import something like a custom model you'll need to find a way to "shuttle" it through a scenario tag, ex: creating a scenario tag that references a crate tag that references your model.

Importing tags from the MCC HEK can be done with the following steps:
1. In Prometheus open the tag repository you want to import the HEK tags into.
2. Click on File->Import->HEK Tags. In the import dialog browse and select the HEK scenario tag you want to import.
> [!NOTE]
> All tags to be imported must be in the tags folder for the HEK tools directory Prometheus is configured to use. You cannot import tags from another folder or HEK tools directory. If your tags folder was setup using a symlink to another directory you must follow the symlink from the HEK tools directory Prometheus is configured to use.

3. Click Next and Prometheus will analyze the scenario and referenced tags. Once the analysis is complete a list of any warnings/errors that were found will be displayed. These issues can include things like missing or incompatible tags, unsupported shader templates found, etc. These issues won't prevent you from importing your tags but it's recommended you fix them before import for best results.
![image](https://github.com/user-attachments/assets/027971f3-8a38-48bd-b799-a4c7a2719785)

4. In the Import Options section you'll be given a list of tags found from analyzing the scenario and can pick which tags to import. By default all tags that are not part of the stock game tag list will be selected