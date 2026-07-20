# C-French-mappings-hydracode

Mapping de idioma humano (Français) → C para [HydraCode](https://github.com/ELBGG/HydraJ-Proyecto-Compiladores), un IDE educativo que transpila palabras clave en un idioma humano a código real.

Este repositorio es un caso de prueba (junto con `Python-Portuguese-mappings-hydracode` y `Java-Japanese-mappings-hydracode`) para el módulo **Mappings** de HydraCode y para el soporte de acentos/scripts no-ASCII en el motor de transpilación (ver el arreglo de límites de palabra Unicode-aware en `TranspilerEngine.ts`, motivado en parte por este mismo mapping — palabras como "être" empiezan con una letra acentuada).

## Cómo probarlo

Dentro de HydraCode: barra de actividades → **Mappings** → "Cargar mapping desde GitHub" → pega `https://github.com/HydraCode-Team/C-French-mappings-hydracode` → Instalar. Una vez instalado, "Français" aparece como opción de idioma humano en Configuración (o en el selector de la barra de estado con un archivo `.c` abierto).

## Formato de `mapping.json`

Ver el README de `Python-mappings-hydracode` para la documentación completa del esquema.

## Contribuir

Para proponer un cambio al vocabulario en francés, abre un PR modificando `mapping.json` directamente.
