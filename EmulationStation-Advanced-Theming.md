## About This Tutorial

In this tutorial I'm going to take you through some of the more advanced features available when creating a theme for Emulationstation and RetroPie.

## Theme Variables

Themes can define variables that can then be referenced later in the the theme.

Variables can be defined at in the theme.xml file using the following format:
```
<variables>
	<variableName>value</variableName>
</variables>


There are also a few predefined variables that are populated based on values in es_systems.cfg.

<!-- Reference variables -->
<color>${themeColor}c0</color>
<path>./art/logo/${system.theme}.svg</path>
```
https://github.com/jrassa/es-theme-carbon-var

---

## System Carousel

Coming Soon.

---

## Adding Video Support

Coming Soon.

---