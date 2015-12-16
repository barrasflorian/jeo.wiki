1. Install Maven using [the instructions of Apache][apache] or use Maven via an IDE:

   * Eclipse: see [m2eclipse][eclipse]
   * Netbeans: see [netbeans][netbeans]

2. Download the source code of JEO:

   * [v1.5.0][1.5] (compatible with Java 5)
   * [v1.8.0][1.8] (compatible with Java 8)

3. Unzip the file.

4. You can directly open the project using an IDE that supports Maven or build the project using the following command:

   _mvn clean install_

   This command reads the Maven configuration files (pom.xml files) and executes the goals clean and install. In JEO, the goal clean removes the previous build and install generates a dynamic library in the following repository:

   _jeo\Common\out\nar\common-{version}-{compiler}-shared\lib\{compiler}\shared\jeo-common-{version}.{extension}_

   where:

   * {compiler} is the name of the compiler,
   * {version} is the version of JEO and
   * {extension} is the extension of the dynamic library (dll or so depending on the OS).

[apache]: <http://maven.apache.org/guides/index.html>
[eclipse]: <http://www.eclipse.org/m2e/>
[netbeans]: <http://wiki.netbeans.org/Maven>

[1.5]: <https://github.com/barrasflorian/jeo/archive/1.5.0.zip>
[1.8]: <https://github.com/barrasflorian/jeo/archive/1.8.0.zip>
