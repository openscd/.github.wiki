
# OpenSCD Organization Migration/Cleanup Plan
The goal aggreed upon at our last in-person meetup was to reduce the number of Repos in OpenSCD down to only those which are common to all. The purpose of this document is to provide everyone with an overview of which repos are going where and who will take care of doing so. It is fully expected that this document will be updated by everyone involved.

Note: It is strongly advisable to "Transfer" repositories instead of "Forking" them when moving to a new organization. This preserves issues, pull requests, stars, and watchers. We could also add a note to the main page of the OpenSCD github organization pointing to this document so if someone cannot find a repo they expected here, it will guide them in finding it.

| Repo Name               | Description                  | Action to be taken | Assignee | Forked from             | New Location |
| ----------------------- | ---------------------------- | ------------------ | -------- | ----------------------- | ------------ |
| .github                 | Organization Repo            | No action needed   | n/a      |                         | n/a          |
| openscd.github.io       | Demo Repo                    | Distribution with only a plug-in store     |          |                         |              |
| oscd-scl                | SCL Util Library             |                    |          |                         |              |
| scl-lib                 | SCL Editing Library          | No action needed   |          | OpenEnergyTools/scl-lib | n/a          |
| oscd-api                | API Definitions              | No action needed   |          |                         | n/a          |
| oscd-extensions         | OpenSCD Namespace extensions | No action needed   |          |                         | n/a          |
| xmlvalidate.js          |                              | No action needed   |          |                         | n/a          |
| open-scd                | Current version of OpenSCD   | Archive & update readme.md & Bring archived issues into CoMPAS            |          |                         | CoMPAS       |
| open-scd-core           | Might be used by Transpower? | Can be archived if Daniel agrees  | Daniel         |                         |              |
| core                    |                              | Can be archived                   |          |                         |              |
| ✅ bedrock                 |                              | Tamas can remove it  | Tamas (done)        |                         |              |
| oscd-dialog             |                              | Can be removed by Jakob Vogelsang and depreciation notice on NPM  | Jakob Vogelsang         |                         |              |
| oscd-filtered-list      |                              | Can be removed by Jakob Vogelsang                   | Jakob Vogelsang         |                         |              |
| oscd-form-elements      |                              | Can be removed by Sander Jansen                   | Sander Jansen         |                         |              |
| oscd-action-pane        |                              | Needs to checked Jakob, Can be removed by Jakob Vogelsang                   | Jakob Vogelsang         |                         |              |
| oscd-tree-grid          |                              | Can be removed by Jakob Vogelsang                    | Jakob Vogelsang         |                         |              |
| oscd-action-icon        |                              | Needs to checked Jakob, Can be removed by Jakob Vogelsang                   | Jakob Vogelsang         |                         |              |
| oscd-finder-list        |                              | Can be removed by Sander Jansen                   | Sander Jansen         |                         |              |
| oscd-tree               |                              | Can be removed by Sander Jansen                   | Sander Jansen         |                         |              |
| oscd-component          |                              | Can be removed by Sander Jansen                   | Sander Jansen         |                         |              |
| oscd-components         |                              | Can be removed by Sander Jansen                   | Sander Jansen         |                         |              |
| oscd-save               |                              | Need to be check with Daniel and Openenergytools (Jakob)                   |  Jakob Vogelsang        |                         |              |
| oscd-open               |                              | Need to be check with Daniel and Openenergytools (Jakob)                    | Jakob Vogelsang         |                         |              |
| oscd-official-plugins   | Reference for plug-in                    | Needs be be moved to CoMPAS                   | Sander          |                         |              |
| scl-template-update     |                              | Forked, need to be archived, Jakob needs to check this wheter is is used in open energytools             | noraeb   | OpenEnergyTools         | com-pas      |
| oscd-template-generator |                              | Forked             | noraeb   | OpenEnergyTools         | com-pas      |
| oscd-publisher          |                              | Moved to CoMPAS, check with Daniel    | noreab   |                         | com-pas             |
| oscd-action-translate   |                              | Jakob will look into it                   | Jakob Vogeslang         |                         |              |
| oscd-plugin-template    | Template to build a plug-in, its outdated                             | Can be removed by Sander Jansen                  | Sander Jansen         |                         |              |
| open-scd-wizarding      |                              | Can be removed by Sander Jansen                     | Sander Jansen         |                         |              |
| OpenSCD [User wiki](https://github.com/openscd/open-scd/wiki)     |                              | Move to CoMPAS wiki for now, let's discuss how to maintian this is the future later                   |          |                         |              |
