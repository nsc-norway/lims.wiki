Config slicer workflow: See https://genologics.zendesk.com/entries/63401195-Managing-Configurations-with-Config-Slicer

* Log on to source server (server with configuration to copy)
* Become the glsjboss user

    `sudo -u glsjboss -i`

* Move into config slicer directory

    `cd /opt/gls/clarity/tools/config-slicer/`

* Generate a manifest file. This gives you options of what to export. Name it (-m option) with `manifest-YYYYDDMM-comment.txt`.

    `java -jar config-slicer-3.0.17.jar -o example -s localhost -u paalmbj -p YourPassw0rd -m manifest-20150415-evaluation-workflow.txt`


