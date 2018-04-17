### Error running $classname: Command line is too long. Shorten command line for $classname

modify .idea/workspace.xml

append content below in \<component name="PropertiesComponent"\>

    <property name="dynamic.classpath" value="true" />