---
name: threejs-3d
description: Model, light and animate 3D scenes with three.js and ship them on the web. Use for 3D web pages, product viewers and interactive scenes.
---

# 3D amb three.js

Els límits d'aquesta skill són de publicació, no de creació. El modelatge és
lliure: apunta al millor resultat que el model d'IA de la sessió sàpiga fer.

## Abans de modelar

Treu del brief, o pregunta d'una sola vegada, què ha de comunicar l'escena, on es
veurà i què hi pot fer la persona. Demana fotos, esbossos o plànols i mira'ls
directament; si es contradiuen, digues-ho. Aclareix quin resultat es vol:

- **Temps real al navegador:** interactiu, amb objectiu de fluïdesa i dispositius.
- **Imatge o vídeo renderitzat:** sense límit de temps per fotograma. A la web
  s'entrega com a imatge o vídeo, sense carregar three.js.

## Modelar

- Tria tu el mètode: geometria procedural, shaders, textures generades, Blender o
  un altre programa si la sessió en té, o un model existent amb llicència vàlida.
  Cap no és obligatori ni preferent. Justifica'l només si condiciona el lliurament.
- No simplifiquis per costum. Una escena feta de cubs i esferes sense treballar no
  és un resultat acabat, tret que sigui l'estil demanat.
- Fes aviat una versió sencera i dedica la major part de l'esforç a mirar-la i
  millorar-la: silueta, proporcions, cantells, materials, llum, ombres i composició.
- Modela amb el model més capaç disponible. Si la sessió principal no va amb el
  nivell `deep` de `routing/policy.json`, canvia de model o delega l'escena sencera a
  `foundation-deep`, amb les referències i els criteris. Mai a un nivell inferior.

## Mirar i corregir

Cap test automàtic no diu si una escena és bona. Renderitza-la, obre les captures
i corregeix primer el que més la delata com a feta per ordinador. Mira-la des de
diversos angles, en moviment si n'hi ha, i a mida de mòbil i d'ordinador.
Quan la donis per acabada, tracta-la com un esborrany: si la sessió permet
subagents, demana una crítica exigent a un que no hi hagi treballat i fes una
altra passada. Dues rondes per defecte, més si l'encàrrec ho demana.
L'aprovació visual final és de la persona: ensenya-li captures.

## Publicar

Per integrar-la en una web, llegeix [Integració web](references/web.md).
Si l'escena supera el pressupost de rendiment, optimitza abans de retallar el
disseny. Si tot i així cal treure detall, explica què es perd i deixa triar.

Retorna captures, mètode, pes i dispositius provats. Un navegador sense GPU
serveix per veure la imatge, no per afirmar fotogrames per segon.
