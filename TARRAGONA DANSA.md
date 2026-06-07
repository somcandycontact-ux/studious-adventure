# DESIGN.MD — Sistema de Diseño
## Colonias Infantiles · Charlie i la Fàbrica de Xocolata × Tarragona Dansa

---

## 1. Identitat de Marca

### Concepte Visual
La proposta combina l'elegància seriosa del branding de **Tarragona Dansa** amb la màgia exuberant i càlida del univers de **Charlie i la Fàbrica de Xocolata**. L'eix estètic és: *sofisticació lúdica* — no infantilitzada, sinó meravellosa. Com si Willy Wonka dirigís una companyia de dansa.

**Paraules clau:** Màgia · Xocolata · Moviment · Meravella · Artesania · Joc · Elegància

---

## 2. Paleta de Colors

### Colors Primaris (extrets del logotip de Tarragona Dansa)

| Nom | Hex | Ús |
|-----|-----|----|
| **Blau Dansa** | `#2D3B6B` | Color corporatiu principal, textos importants, elements d'identitat |
| **Blanc Pur** | `#FFFFFF` | Fons principals, espai negatiu, text sobre colors foscos |

### Colors Secundaris (univers Charlie)

| Nom | Hex | Ús |
|-----|-----|----|
| **Xocolata Fosc** | `#3B1A08` | Fons alternatius, elements decoratius, contrast profund |
| **Xocolata Calid** | `#7B3F00` | Accents marrons, botons secundaris, textures |
| **Caramel Daurat** | `#D48B2F` | Highlights, decoració, detalls daurats, títols festius |
| **Caramel Clar** | `#F5C469` | Fons càlids suaus, etiquetes, targetes |
| **Menta Wonka** | `#4CAF7D` | Accents de contrast, botons d'acció positiva, il·lustracions |
| **Vermell Caramel** | `#C0392B` | Alertes, accents vius, detalls especials |
| **Malva Dolç** | `#8E44AD` | Màgia, elements de fantasia, detalls especials |

### Gradients Principals

```css
/* Gradient xocolata fonent */
background: linear-gradient(135deg, #3B1A08 0%, #7B3F00 50%, #D48B2F 100%);

/* Gradient corporatiu màgic */
background: linear-gradient(180deg, #2D3B6B 0%, #1a2444 100%);

/* Gradient caramel dolç */
background: linear-gradient(120deg, #F5C469 0%, #D48B2F 100%);
```

### Tokens CSS

```css
:root {
  /* Tarragona Dansa */
  --color-brand-primary: #2D3B6B;
  --color-brand-dark: #1a2444;
  --color-brand-white: #FFFFFF;

  /* Charlie Universe */
  --color-choco-dark: #3B1A08;
  --color-choco-mid: #7B3F00;
  --color-caramel: #D48B2F;
  --color-caramel-light: #F5C469;
  --color-mint: #4CAF7D;
  --color-candy-red: #C0392B;
  --color-wonka-purple: #8E44AD;

  /* Neutres */
  --color-neutral-100: #FAF7F2;
  --color-neutral-200: #EDE3D5;
  --color-neutral-800: #2C2416;
}
```

---

## 3. Tipografia

### Font Principal
**TT Fors Trial Bold** — Font corporativa de Tarragona Dansa (arxiu proporcionat: `TT_Fors_Trial_Bold.ttf`)

```css
@font-face {
  font-family: 'TT Fors Trial';
  src: url('TT_Fors_Trial_Bold.ttf') format('truetype');
  font-weight: 700;
  font-style: normal;
}
```

**Ús:** Títols principals, nom de l'esdeveniment, capçaleres de secció, logotip textual.

### Font Secundària — Display Màgica
**Libre Baskerville** o **Playfair Display** (Google Fonts, lliure) per a subtítols i cites.

**Ús:** Subtítols, cites, text d'ambient, missatges especials de Wonka.

### Font de Cos
**DM Sans** o **Nunito** (Google Fonts) — llegible, rodona i amigable per a nens però no infantilitzada.

**Ús:** Textos llargs, descripcions, informació pràctica.

### Escala Tipogràfica

```css
:root {
  --font-brand: 'TT Fors Trial', sans-serif;
  --font-display: 'Playfair Display', serif;
  --font-body: 'Nunito', sans-serif;

  --text-xs:   0.75rem;   /* 12px */
  --text-sm:   0.875rem;  /* 14px */
  --text-base: 1rem;      /* 16px */
  --text-lg:   1.25rem;   /* 20px */
  --text-xl:   1.5rem;    /* 24px */
  --text-2xl:  2rem;      /* 32px */
  --text-3xl:  2.75rem;   /* 44px */
  --text-4xl:  3.5rem;    /* 56px */
  --text-hero: 5rem;      /* 80px */
}
```

### Jerarquia

| Nivell | Font | Pes | Mida | Color |
|--------|------|-----|------|-------|
| Hero / Logotip | TT Fors Trial Bold | 700 | `--text-hero` | `--color-brand-primary` o `--color-caramel` |
| H1 | TT Fors Trial Bold | 700 | `--text-4xl` | `--color-brand-primary` |
| H2 | Playfair Display | 700 | `--text-3xl` | `--color-choco-dark` o `--color-caramel` |
| H3 | TT Fors Trial Bold | 700 | `--text-2xl` | `--color-brand-primary` |
| Body | Nunito | 400 | `--text-base` | `--color-neutral-800` |
| Caption | Nunito | 600 | `--text-sm` | `--color-choco-mid` |

---

## 4. Iconografia i Elements Visuals

### Motius Decoratius Principals
- 🍫 Rajoles de xocolata i textures de cacau
- ✨ Espurnes i partícules màgiques daurades
- 🎩 Barrets de copa (Wonka)
- 🌀 Espirals i elements fluids (referència als moviments de dansa)
- 🎭 Elements coreogràfics — siluetes en moviment
- 🏭 Xemeneies de la fàbrica (tractades de forma estilitzada i elegant)
- 🍬 Caramels i llaminadures geomètriques com a decoració puntual

### Estil Il·lustratiu
- **Línia neta** amb ompliment pla o degradats suaus
- Inspiració en la il·lustració editorial dels anys 60-70 (estil Quentin Blake per a Roald Dahl, però més net)
- Siluetes de balladors integrades amb elements de la fàbrica
- **No** clip art infantil ni estètica cartoon llampant

### Textures
- Paper de xocolata (foil daurat lleuger)
- Textura de cacau/marbre de xocolata per a fons
- Patró de ratlles diagonals subtils (referència als embolcalls de xocolata)

---

## 5. Espai i Layout

### Grid
- **Mòbil:** 4 columnes, 16px gutters
- **Tablet:** 8 columnes, 24px gutters
- **Desktop:** 12 columnes, 32px gutters

### Espaiat Base

```css
:root {
  --space-1:  4px;
  --space-2:  8px;
  --space-3:  12px;
  --space-4:  16px;
  --space-6:  24px;
  --space-8:  32px;
  --space-12: 48px;
  --space-16: 64px;
  --space-24: 96px;
}
```

### Border Radius

```css
:root {
  --radius-sm:  4px;
  --radius-md:  8px;
  --radius-lg:  16px;
  --radius-xl:  24px;
  --radius-pill: 999px;  /* Per a etiquetes i botons */
}
```

---

## 6. Components Principals

### Botó Primari
```css
.btn-primary {
  background: var(--color-brand-primary);
  color: var(--color-brand-white);
  font-family: var(--font-brand);
  font-weight: 700;
  padding: var(--space-3) var(--space-8);
  border-radius: var(--radius-pill);
  border: 2px solid transparent;
  transition: all 0.2s ease;
}
.btn-primary:hover {
  background: var(--color-caramel);
  color: var(--color-choco-dark);
}
```

### Botó Secundari / Màgic
```css
.btn-magic {
  background: var(--color-caramel);
  color: var(--color-choco-dark);
  font-family: var(--font-brand);
  font-weight: 700;
  padding: var(--space-3) var(--space-8);
  border-radius: var(--radius-pill);
  box-shadow: 0 4px 16px rgba(212, 139, 47, 0.4);
}
```

### Targeta / Card
- Fons `--color-neutral-100` o `--color-caramel-light`
- Vora esquerra de 4px en `--color-brand-primary`
- Ombra suau: `0 2px 12px rgba(43, 26, 8, 0.12)`
- Radius: `--radius-lg`

### Badge / Etiqueta
- Font: TT Fors Trial Bold
- Forma: pill (`--radius-pill`)
- Variants: blau corporatiu, caramel daurat, menta Wonka

---

## 7. Veu i To

### Tarragona Dansa
- Seriosa però accessible
- Professional, artística
- Compromesa amb la qualitat

### Charlie & la Fàbrica
- Meravellosa i imaginativa
- Càlida, inclusiva, emotiva
- Lleument misteriosa i màgica

### Combinació per a les Colònies
- **To: "Màgia professional"**
- Textos entusiastes però ben escrits
- Evitar excés d'exclamacions
- Usar metàfores del xocolata i la dansa: *"On cada pas és una recepta secreta"*, *"La fàbrica de les coreografies impossibles"*

---

## 8. Aplicació per Suports

### Materials Impresos
- Fons blanc o crema (`--color-neutral-100`)
- Logotip Tarragona Dansa en `--color-brand-primary`
- Accents decoratius en `--color-caramel` i `--color-caramel-light`
- Tipografia TT Fors Trial Bold per a tot el que sigui títol

### Materials Digitals (Xarxes, Web, Presentacions)
- Fons foscos (`--color-choco-dark`) per a màxim impacte visual
- Text en `--color-caramel-light` o blanc
- Gradients de xocolata per a banneres i portades

### Samarretes / Merchandising
- Logotip Tarragona Dansa en blanc sobre `--color-brand-primary`
- O logotip en `--color-caramel` sobre `--color-choco-dark`

---

## 9. Combinació de Marques — Regles d'Ús

1. El logotip de **Tarragona Dansa** sempre ha de ser visible i en posició de respecte (mai deformat, mai cobert)
2. Els elements de **Charlie** actuen com a *decoració i ambient*, no com a identitat principal
3. El color **blau corporatiu** (`#2D3B6B`) és el pont entre els dos universos — és el color de formalitat i qualitat
4. El **caramel daurat** (`#D48B2F`) és el color màgic — actua com a accent en tots dos universos
5. Mai usar els colors de la marca Warner Bros. oficials (vermell/daurat massa saturats) — adaptar sempre a la paleta definida aquí

---

## 10. Inspiració i Referents

- **Branding:** Wes Anderson (composició simètrica, paletes càlides i precises)
- **Il·lustració:** Quentin Blake reinterpretat en estil net editorial
- **Tipografia:** Cartells de teatre clàssic europeu dels anys 60
- **Color:** Capsa de xocolata Neuhaus o Godiva combinada amb cartelleria de dansa contemporània

---

*Document generat per al projecte Colònies Infantils 2026 · Tarragona Dansa × Charlie i la Fàbrica de Xocolata*
*Versió 1.0 — Juny 2026*
