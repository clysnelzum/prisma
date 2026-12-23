cmake_minimum_required(VERSION 3.15)
project(launcher Java)
find_package(Java 1.7 REQUIRED COMPONENTS Development)

include(UseJava)
set(CMAKE_JAVA_JAR_ENTRY_POINT org.prisma.EntryPoint)
set(CMAKE_JAVA_COMPILE_FLAGS -target 8 -source 8)

set(SRC
    org/prisma/EntryPoint.java
    org/prisma/launcher/Launcher.java
    org/prisma/launcher/impl/AbstractLauncher.java
    org/prisma/launcher/impl/StandardLauncher.java
    org/prisma/exception/ParameterNotFoundException.java
    org/prisma/exception/ParseException.java
    org/prisma/utils/Parameters.java
    org/prisma/utils/ReflectionUtils.java
    org/prisma/utils/logging/Level.java
    org/prisma/utils/logging/Log.java
    org/prisma/legacy/LegacyProxy.java
)

set(LEGACY_SRC
    legacy/org/prisma/legacy/LegacyFrame.java
    legacy/org/prisma/legacy/LegacyLauncher.java
    legacy/org/prisma/legacy/fix/online/Handler.java
    legacy/org/prisma/legacy/fix/online/OnlineFixes.java
    legacy/org/prisma/legacy/fix/online/OnlineModeFix.java
    legacy/org/prisma/legacy/fix/online/SkinFix.java
    legacy/org/prisma/legacy/utils/Base64.java
    legacy/org/prisma/legacy/utils/api/MojangApi.java
    legacy/org/prisma/legacy/utils/api/Texture.java
    legacy/org/prisma/legacy/utils/json/JsonParseException.java
    legacy/org/prisma/legacy/utils/json/JsonParser.java
    legacy/org/prisma/legacy/utils/url/ByteArrayUrlConnection.java
    legacy/org/prisma/legacy/utils/url/UrlUtils.java
    legacy/net/minecraft/Launcher.java
    legacy/org/prisma/legacy/LegacyProxy.java
)

add_jar(NewLaunch ${SRC})
add_jar(NewLaunchLegacy ${LEGACY_SRC} INCLUDE_JARS NewLaunch)
install_jar(NewLaunch "${JARS_DEST_DIR}")
install_jar(NewLaunchLegacy "${JARS_DEST_DIR}")
