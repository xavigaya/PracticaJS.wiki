## Què són les Dades Primitives
> *Un tipus de dada és la definició del conjunt de valors vàlids que poden
prendre unes dades i el conjunt de transformacions que s’hi pot fer.* <sup>[1](./Nivell-B%C3%A0sic---Tipus-de-Dades-Primitives#1-estructura-dun-programa-inform%C3%A0tic-tipus-de-dades-simples-ioc---institut-obert-de-catalunya-httpsiocxteccatmaterialsfpmaterialsic_s_infinf_ic_s_m03webhtmlmediafp_asix_m03_u1_pdfindexpdf)</sup>

Les dades primitives són els **valors més bàsics** que poden tenir les variables en un llenguatge de programació. Aquests tipus de dades ens permeten crear objectes o altres tipus de dades més complexes.

## Tipus de dades primitives
| Tipus | Descripció | Exemple / Valors |
| :---  | :----: | :--- |
| `undefined` | qualsevol variable que no té cap valor assignat té el valor `undefined` | |
| `null` | el tipus *null* només té un valor que és `null` | |
| `boolean` | aquest tipus de dades pot tenir dos valor `true` o `false` | |
| `string` | per representar dades de text. És una seqüència de caràcters UTF-16 | |
| `number` | per representar dades de numèriques | |
| `object` | per representar dades complexes que contenen varies dades | |

*Font de la informació* <sup>[2](./Nivell-B%C3%A0sic---Tipus-de-Dades-Primitives#2-primitive-data-types-100daysofvanillajs-what-is-javascript-primitive-data-types--let-var-and-const-httpsdevtotaeluralexis100daysofvanillajs-what-is-javascript-primitive-data-types-let-var-and-const-4040primitive-data-types)</sup>

## Com podem saber de quin tipus és una dada?
Per saber de quin tipus és una dada, podem utilitzar la funció `typeof()`.

[Obriu la consola](https://github.com/xavigaya/PracticaJS/wiki/Nivell-B%C3%A0sic---Comencem#acc%C3%A9s-a-la-consola-en-alguns-navegadors) i teclegeu el següent:
  ```
    > typeof(true)
    < "boolean"    // això és el que ens retornarà

    > typeof 5
    < "number"

    > typeof "hola"
    < "string"

    > typeof a
    < "undefined"

    > typeof null
    < "object"
  ```

Més endavant veurem que podem operar amb les dades, siguin del tipus que siguin, però depenent del tipus, podrem fer unes operacions o unes altres.

---
#### Referències
###### 1: *Estructura d'un programa informàtic. Tipus de dades simples*, IOC - Institut Obert de Catalunya, [https://ioc.xtec.cat/materials/FP/Materials/IC_S_INF/INF_IC_S_M03/web/html/media/fp_asix_m03_u1_pdfindex.pdf](https://ioc.xtec.cat/materials/FP/Materials/IC_S_INF/INF_IC_S_M03/web/html/media/fp_asix_m03_u1_pdfindex.pdf)
###### 2: *Primitive Data TYpes*, #100DaysOfVanillaJS: What is JavaScript, Primitive Data Types & Let, Var and Const, [https://dev.to/taeluralexis/100daysofvanillajs-what-is-javascript-primitive-data-types-let-var-and-const-4040#primitive-data-types](https://dev.to/taeluralexis/100daysofvanillajs-what-is-javascript-primitive-data-types-let-var-and-const-4040#primitive-data-types)
