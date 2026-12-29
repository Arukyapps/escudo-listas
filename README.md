# Escudo · listas firmadas

Listas semanales firmadas para la app **Escudo**: una misma lista alimenta
los dos escáneres (Vigilante y Anti-fraude) y la de fraudes conocidos.
GitHub Pages las sirve gratis por HTTPS; Escudo las descarga, verifica la
firma ECDSA con la clave pública que lleva dentro y solo entonces las
aplica. El cotejo sigue siendo dentro del móvil: ningún registro sale fuera.

## Qué hay aquí

| Archivo | Qué es |
|---|---|
| `vigilante.json` + `.sig` | Dominios de estafa (rojo) y rastreo (ámbar) para Vigilante/Anti-fraude |
| `fraudes.json` + `.sig` | Últimos fraudes conocidos |
| `antivirus.json` + `.sig` | Apps espía conocidas (paquete+certificado) y huellas SHA-256 de archivos malos Android |
| `filtraciones.json` + `.sig` | Avisos de filtraciones de empresas verificadas |

> ✅ **Lista real, versión 4 (29 dic 2026):** `vigilante.json` trae
> 5.000 dominios reales de Phishing.Database filtrados (902 `.es`,
> 2.402 con prioridad España) + 22 de rastreo, firmado y verificado.
> La fuente descargada ese día tenía 393.388 dominios y su sha256
> publicado cuadró; se retiraron 63 oficiales protegidos/rastreo,
> 14.867 redundantes y 6.085 inválidos. Respecto a la v3 se quedan
> 4.880 dominios que siguen activos y entran 120 nuevos.

Direcciones que lee Escudo (con cada `.sig` en la misma dirección + `.sig`):

- `https://arukyapps.github.io/escudo-listas/vigilante.json`
- `https://arukyapps.github.io/escudo-listas/fraudes.json`
- `https://arukyapps.github.io/escudo-listas/antivirus.json`
- `https://arukyapps.github.io/escudo-listas/filtraciones.json`

## Fuente y atribución (MIT)

Los dominios de estafa salen de **Phishing.Database**
(https://github.com/Phishing-Database/Phishing.Database), archivo oficial
`phishing-domains-ACTIVE.txt` (dominios de phishing activos), con licencia
MIT. No se copia código de ese proyecto; solo se procesan sus datos.

```
MIT License

Copyright (c) 2018-2025 Mitchell Krog - @mitchellkrogza
Copyright (c) 2018-2025 Nissar Chababy - @funilrys
Copyright (c) 2018-2025 Phishing.Database Contributors - @Phishing-Database

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Cómo se construye la lista (fuera del móvil)

La fuente completa ronda los 388.000 dominios activos: demasiado para una
app ligera. El procesado, en local:

1. Descarga `phishing-domains-ACTIVE.txt` de la fuente oficial.
2. Normaliza y descarta IPs, basura y duplicados.
3. Retira oficiales protegidos (bancos, Microsoft, Google, Meta…) y el
   rastreo conocido, para no pintar de rojo a un oficial.
4. Retira subdominios redundantes (si el padre está, cubre a los hijos).
5. Prioriza España: dominios `.es`, marcas españolas y cebos en español
   (correos, hacienda, paquete retenido…) van primero.
6. Corta a **5.000 dominios**, el tope que acepta Escudo, y firma el JSON.

La `version` siempre sube: Escudo rechaza una lista más vieja que la que
ya tiene (anti-retroceso). Si la firma o el formato fallan, rechaza la
lista entera y conserva la anterior.

## La clave privada no vive aquí

La firma es ECDSA P-256 con SHA-256. La clave privada se custodia fuera
de este repositorio y **nunca** se sube a GitHub: quien la tenga puede
firmar una lista falsa que Escudo aceptaría. La renovación semanal se
firma en local y se sube el resultado; no se mete la clave en GitHub
Actions.

## Límites, sin humo

- Puede haber falsos positivos: por eso los oficiales van protegidos y
  nada se bloquea solo; decide el usuario.
- Verde es «sin señales en la lista», no una garantía.
- Un DNS cifrado propio o el DNS privado pueden saltarse el Vigilante.
- La lista es una selección de 5.000 con prioridad España, no la fuente
  entera: fuera de esa selección, manda la señal de suplantación de la app.

## Lista antivirus (v2, 29 dic 2026)

513 paquetes de 133 familias stalkerware con 370 certificados
y 151 huellas SHA-256 de campañas Android. Fuentes con
licencia limpia citadas dentro de la lista: Echap /
Coalition Against Stalkerware (CC BY 4.0, solo stalkerware,
sin watchware) y ESET Research malware-ioc (BSD-2-Clause,
Copyright (c) ESET). Freno anti-falso-positivo: protegidos
de casa/oficiales y consulta CIRCL hashlookup/NSRL por
huella al generar (151 comprobadas, ninguna conocida buena).
Caza lo conocido: malware nuevo o con un byte cambiado no
coincide. Sin aval de las fuentes citadas. La v2 (29 dic 2026)
regeneró desde las fuentes y salió idéntica en paquetes y
huellas a la v1: las fuentes no habían cambiado esa semana.

## Fraudes y filtraciones

`fraudes.json` v1 (diciembre de 2026) y `filtraciones.json` v1
(24 dic 2026, Endesa y Milanuncios verificados) siguen vigentes;
solo se renuevan cuando hay casos nuevos verificados.
