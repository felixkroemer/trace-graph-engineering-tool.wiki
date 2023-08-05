# Startup error

problem: "Error installing bundle listed in startup.properties with url: mvn:org.apache.karaf.features/org.apache.karaf.features.core/4.3.7 and startlevel: 15"

temporary fix: $env:EXTRA_JAVA_OPTS = "-Djdk.util.zip.disableZip64ExtraFieldValidation=true"

* https://github.com/openhab/openhab-docker/issues/165
* https://stackoverflow.com/questions/76755716/cytoscape-error-error-installing-bundle-listed-in-startup-properties