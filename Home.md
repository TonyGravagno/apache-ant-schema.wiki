General notes to start...

1. I'm using VSCode and the full Visual Studio for this project/repo. I use Eclipse and other tools for various other projects. My goal here is not to provide a how-to for others to duplicate what I'm doing, but simply to provide a couple helpful schema files. So I will not be enhancing instructions for other tools or explaining the tools. The tools are not important for the purposes of this repo, only the results of what comes from the tooling.
1. The file ant.xml is a very simple ant build file with a single target that does nothing but generate the DTD file.
1. The ant.dtd file is what comes from ant.xml. The original file is available in history but the most recent version includes many manual tweaks to improve on it.
1. The ant.xsd file is what's generated from the DTD. At this moment it is exactly what comes from Visual Studio when morphing the DTD to XSD, but that may change.
1. The ant_dtd.xml file is a sample of a file that can be validated in an IDE using the DTD. It includes sample tasks to confirm that changes to the DTD were effective. The ant file is not intended to actually do anything. It's just there to verify syntax.
1. The ant_xsd.xml file is a sample of a file that can be validated in an IDE using the XSD ... same notes as above.


