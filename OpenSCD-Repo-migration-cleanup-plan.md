
# OpenSCD Organization Migration/Cleanup Plan
The goal aggreed upon at our last in-person meetup was to reduce the number of Repos in OpenSCD down to only those which are common to all. The purpose of this document is to provide everyone with an overview of which repos are going where and who will take care of doing so. It is fully expected that this document will be updated by everyone involved.

Note: It is strongly advisable to "Transfer" repositories instead of "Forking" them when moving to a new organization. This preserves issues, pull requests, stars, and watchers. We could also add a note to the main page of the OpenSCD github organization pointing to this document so if someone cannot find a repo they expected here, it will guide them in finding it.

| Repo Name               | Description                  | Action to be taken | Assignee | Forked from             | New Location |
| ----------------------- | ---------------------------- | ------------------ | -------- | ----------------------- | ------------ |
| .github                 | Organization Repo            | No action needed   | n/a      |                         | n/a          |
| openscd.github.io       | Demo Repo                    | Distribution with only a plug-in store; Put in the readme: no longer maintained | Stephan or Christian (for next year)  |                         |              |
| ✅ oscd-scl                | SCL Util Library             | It's removed, please remove it from NPM     | Stephen   |                         |              |
| scl-lib                 | SCL Editing Library          | No action needed   |          | OpenEnergyTools/scl-lib | n/a          |
| oscd-api                | API Definitions              | No action needed   |          |                         | n/a          |
| oscd-extensions         | OpenSCD Namespace extensions | No action needed   |          |                         | n/a          |
| xmlvalidate.js          |                              | No action needed   |          |                         | n/a          |
| ✅ open-scd                | Current version of OpenSCD   | Archive & update readme.md and link to CoMPAS & Bring archived issues into CoMPAS  | Sander         |                         | CoMPAS       |
| open-scd-core           | Might be used by Transpower? | Can be archived if Daniel agrees  | Jakob Vogelsang         |                         |              |
| ✅ core                    |                              | Can be archived and trigger Tamas                  | Sander         |                         |              |
| ✅ bedrock              |                           | Tamas can remove it  | Tamas (done)        |                         |              |
| ✅ oscd-dialog             |                              | Remove the repository  | Jakob Vogelsang         |                         |              |
| ✅ oscd-filtered-list      |                              | Can be removed                   | Sander         |                         |              |
| ✅ oscd-form-elements      |                              | Can be removed                   | Sander |                         |              |
| ✅ oscd-action-pane        |                              | Needs to checked Jakob, Can be removed by Jakob Vogelsang (archived for now) | Jakob Vogelsang         |                         |              |
| ✅ oscd-tree-grid          |                              | Can be removed                    | Sander         |                         |              |
| ✅ oscd-action-icon        |                              | Needs to checked Jakob, Can be removed by Jakob Vogelsang                   | Jakob Vogelsang         |                         |              |
| ✅ oscd-finder-list        |                              | Can be removed by Sander Jansen                   | Sander Jansen         |                         |              |
| ✅ oscd-tree               |                              | Can be removed by Sander Jansen                   | Sander Jansen         |                         |              |
| ✅ oscd-component          |                              | Can be removed by Sander Jansen                   | Sander Jansen         |                         |              |
| ✅ oscd-components         |                              | Can be removed by Sander Jansen                   | Sander Jansen         |                         |              |
| ✅ oscd-save               |                              | Archive  / Need to be check with Daniel and Openenergytools (Jakob)                   |  Sander        |                         |              |
| ✅ oscd-open               |                              | Arhive  / Need to be check with Daniel and Openenergytools (Jakob)                    | Sander         |                         |              |
| ✅ oscd-official-plugins   | Reference for plug-in                    | Needs be be moved to CoMPAS                   | Sander          |                         |              |
| ✅ scl-template-update     |                              | Needs to be checked with Nora (done) | Sander   | OpenEnergyTools         | com-pas      |
| ✅ oscd-template-generator |                              | Needs to be checked with Nora (done) | Sander   | OpenEnergyTools         | com-pas      |
| ✅ oscd-publisher          |                              | Moved to CoMPAS    | noreab   |                         | com-pas             |
| ✅ oscd-action-translate   |                              | Can be removed     | Sander         |                         |              |
| ✅ oscd-plugin-template    | Template to build a plug-in, its outdated | Can be removed by Sander Jansen                  | Sander Jansen         |                         |              |
| ✅ open-scd-wizarding      |                    | Can be removed by Sander Jansen         | Sander Jansen        |            |              |
| ✅ oscd-new      |                    | Can be removed by Sander Jansen         | Sander Jansen        |            |              |
| ✅ Documentation     |                    | Can be removed by Sander Jansen         | Sander Jansen        |            |              |
| ✅ .community |                    | Can be removed by Sander Jansen         | Sander Jansen        |            |              |
| ✅ OpenSCD [User wiki](https://github.com/openscd/open-scd/wiki)     |                              | Move to CoMPAS-OpenSCD wiki for now, let's discuss how to maintian this is the future later                   |          |                         |              |
