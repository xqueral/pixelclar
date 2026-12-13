# 🖼️ PixelClar — Estudi Local de Redimensió d'Imatges

[![Privacitat](https://img.shields.io/badge/Privacitat-100%25_Local-059669?style=flat-square)](#privacitat-i-funcionament-local)
[![Tecnologia](https://img.shields.io/badge/Tecnologia-HTML5_%7C_Canvas_%7C_Tailwind-0284c7?style=flat-square)](#estructura-del-projecte)
[![Web en viu](https://img.shields.io/badge/Aplicaci%C3%B3-Obrir_en_viu-ea580c?style=flat-square)](https://xqueral.github.io/pixelclar/)

**PixelClar** és una aplicació web **100% local i privada** per redimensionar imatges i carpetes senceres sense perdre qualitat, directament des del navegador. Permet ajustar percentatges, píxels, resolució en DPI i compressió, eliminar el fons automàticament en PNG transparent, aplicar millores de color i afegir marques d'aigua sense enviar cap dada a internet.

👉 **[Prova l'aplicació en viu aquí](https://xqueral.github.io/pixelclar/)**

---

## ✨ Característiques principals

* **🔒 Privacitat Total (100% Local):** Tot el processament es realitza a la memòria RAM del teu navegador mitjançant HTML5 Canvas. Cap imatge s'envia ni s'emmagatzema a cap servidor extern.
* **📐 Redimensió d'Alta Precisió Multi-pas:** Redueix o amplia fotografies per percentatge (`5%` – `500%`) o per píxels exactes amb reescalat progressiu per evitar la pèrdua de nitidesa, mantenint o alliberant la relació d'aspecte.
* **⚡ Ajustament Bàsic per a Web en 1 Clic:** Optimitza qualsevol imatge a `1280 px` d'amplada, `85%` de qualitat i `72 DPI` amb un sol botó.
* **🖨️ Control de Qualitat i DPI:** Desplegables independents per ajustar la compressió (`35%` a `100%`), el format de sortida (**JPG**, **PNG**, **WEBP**) i la resolució en **DPI** (`72`, `96`, `150`, `300`, `600` o personalitzada) incrustada a les metadades binàries de l'arxiu.
* **🪄 Millores d'Imatge i Eliminació de Fons (PNG):** Controls en temps real per a brillantor, contrast, saturació, nitidesa extra, escala de grisos, sèpia i **eliminació automàtica del fons** amb exportació en PNG transparent.
* **🛡️ Màscara d'Aigua (Watermark):** Afegeix signatures de text personalitzat o logotips propis en 9 posicions diferents o en mosaic diagonal repetit.
* **📁 Processament per Lots i Carpetes Senceres:** Puja una carpeta completa (incloent-hi subcarpetes), aplica els mateixos paràmetres a totes les imatges i descarrega-les juntes en un arxiu **ZIP** o directament a una carpeta del teu ordinador.
* **🎨 Interfície Personalitzable i Manual Integrat:** Inclou mode clar/fosc, 5 paletes de colors, comparador visual *Original / Resultat*, ajuda contextual en passar el ratolí (`i`) i manual d'ús dins la mateixa aplicació.

---

## 🚀 Com fer-la servir

1. **En línia (recomanat):** Obre [https://xqueral.github.io/pixelclar/](https://xqueral.github.io/pixelclar/) des de qualsevol navegador modern (Chrome, Edge, Firefox, Safari).
2. **En local (sense connexió a internet):** Descarrega el fitxer `index.html` d'aquest repositori i obre'l amb doble clic al teu ordinador.

---

## 📂 Estructura del projecte

```text
pixelclar/
├── index.html   # Aplicació completa autocontinguda (interfície, motor de processament i manual)
└── README.md    # Documentació i presentació del repositori
```

---

## 🛡️ Privacitat i funcionament local

A diferència d'altres eines en línia que pugen les teves fotografies personals o professionals al núvol per processar-les, **PixelClar** executa tots els algoritmes de tractament d'imatge, injecció de metadades DPI i empaquetat ZIP íntegrament al dispositiu de l'usuari. Pots fer-la servir fins i tot sense connexió a internet un cop carregada la pàgina.