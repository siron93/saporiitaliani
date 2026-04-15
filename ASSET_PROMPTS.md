# Sapori Italiani — Asset Generation Prompts

These are the image prompts for every visual placeholder in the site. Every image references a file path in `/assets/` — generate the image and save it under that exact filename so the HTML picks it up automatically.

## Global art direction (apply to every prompt)

Use this paragraph as a **style suffix** for every prompt below. It keeps the whole site cohesive with the business card's watercolor + tricolore feel.

> Style: warm, hand-painted watercolor + soft photographic feel, painterly texture on cream paper, palette of warm cream (#faf6ef), terracotta, olive green, deep red, Tuscan gold and earthy brown. Natural soft window light, shallow depth of field. Rustic, artisanal, elegant. No text, no logos, no watermarks. 16:9 or as specified per shot. High detail, editorial food / lifestyle photography crossed with watercolor illustration.

If your generator supports a "negative prompt", add: `text, words, captions, watermark, logo, garish colors, plastic, neon, frozen food, supermarket packaging, low quality`.

---

## 1. Hero background — `assets/hero-tuscany.jpg`

**Aspect:** 16:9 (recommended ≥ 2400×1350)

> Sweeping watercolor-photo hybrid landscape of Tuscan countryside in golden hour: rolling hills, a winding cypress-lined road, an old stone farmhouse, vineyards and olive groves. Soft atmospheric haze, dusty gold and sage-green palette, painterly brushwork blending into photographic detail. Wide cinematic composition with empty sky in the upper third for overlay text. Warm, romantic, inviting.

---

## 2. About — `assets/about-stand.jpg`

**Aspect:** 4:5 portrait (≥ 1600×2000)

> A welcoming Italian deli market stand at a European weekly market. Wooden counter draped with a cream linen cloth. On display: whole wheels of Parmigiano, hanging Prosciutto and salami, terracotta bowls of green and black olives, jars of sun-dried tomatoes, baskets of crusty bread. Behind the counter, a friendly Italian gentleman in a white apron arranging cheese, soft smile, mid-50s. Soft morning sunlight, painterly watercolor edges, shallow depth of field, warm and inviting.

---

## 3. Product — Cheese — `assets/prod-formaggi.jpg`

**Aspect:** 4:3 (≥ 1600×1200)

> A rustic wooden board with an Italian cheese selection: a wedge of aged Parmigiano Reggiano with crystalline texture, a half-wheel of Pecorino, a creamy fresh Burrata torn open, a slice of veined Gorgonzola, a few walnuts and dried figs. Dripping honey in a small ceramic spoon. Cream linen background, warm golden light, watercolor painterly tones around edges. Editorial food photography.

---

## 4. Product — Salumi — `assets/prod-salumi.jpg`

**Aspect:** 4:3

> An Italian charcuterie board: thinly sliced Prosciutto di Parma draped in waves, slices of Salame Milano, rolled Mortadella with pistachios visible, dark Bresaola, a hanging string of small salametti in the background. Rustic wooden board, sprig of rosemary, a few peppercorns. Warm light, painterly watercolor edges, shallow depth of field.

---

## 5. Product — Olives & Antipasti — `assets/prod-olive.jpg`

**Aspect:** 4:3

> A close overhead shot of small terracotta and ceramic bowls filled with Italian antipasti: large green Castelvetrano olives glistening with oil, dark Taggiasche olives, marinated artichoke hearts, sun-dried tomatoes in oil, roasted red peppers, caperberries. Sprigs of fresh basil and oregano. Cream paper / linen surface, dappled warm light, painterly watercolor wash on edges.

---

## 6. Product — Pasta & Sugo — `assets/prod-pasta.jpg`

**Aspect:** 4:3

> Artisanal Italian dried pasta arranged on rustic wood: nests of tagliatelle, hand-rolled orecchiette, ridged rigatoni, small ravioli. A glass jar of San Marzano tomato sauce with the lid off, fresh basil leaves, a halved tomato, a small bowl of grated Parmigiano. Warm afternoon sunlight, painterly watercolor tones, editorial food styling.

---

## 7. Product — Oil & Vinegar — `assets/prod-olio.jpg`

**Aspect:** 4:3

> A still life of premium Italian oil and vinegar: a tall dark green bottle of extra virgin olive oil (no labels), a smaller dark amber bottle of Aceto Balsamico di Modena, a shallow ceramic dish with a pool of golden olive oil, a few fresh olives on the branch with leaves, a sprig of rosemary. Soft directional light from the side, watercolor painterly edges, warm cream backdrop.

---

## 8. Product — Sweets / Dolci — `assets/prod-dolci.jpg`

**Aspect:** 4:3

> An Italian sweets selection on a cream linen napkin: a small stack of Cantuccini almond biscuits, scattered Amaretti cookies, a slice of Panettone showing candied fruit and raisins, a few whole almonds and a small espresso cup beside them. Warm afternoon light, painterly watercolor tones around edges, soft shadows.

---

## 9. Contact — `assets/contact-basket.jpg`

**Aspect:** 4:5 portrait (≥ 1600×2000)

> An elegant Italian gift basket / hamper, woven natural wicker, lined with cream cloth, filled with a bottle of olive oil, a wedge of Parmigiano wrapped in paper, a small Salame, a jar of olives, a packet of pasta, a panettone box (no readable labels), and a sprig of fresh rosemary tucked in. Cream paper background, soft natural window light, painterly watercolor edges. Warm, inviting, gift-like.

---

## Optional — Favicon / social — `assets/favicon.png` & `assets/og-image.jpg`

**Favicon (512×512, square):**

> Centered watercolor monogram-style mark: a stylised olive branch curving around the silhouette of a Tuscan cypress hill, in olive green and gold on a cream background. Subtle Italian tricolore ribbon arc above. Clean, simple, recognisable at small sizes. No text.

**Open Graph image — `assets/og-image.jpg` (1200×630):**

> A horizontal hero composition: Tuscan landscape on the left fading into a beautifully styled Italian deli board on the right (Parmigiano wedge, Prosciutto slices, olives, olive oil bottle). Warm golden light, painterly watercolor tones, generous empty space in the upper third for the brand name to be added in post. Cohesive cream and earthy palette. No text in the image itself.

---

## Tips when generating

- Generate **2–3 variations per shot** and pick the one whose lighting and palette best matches the others — consistency across the gallery matters more than any single image.
- If a generator over-saturates colors, add `muted, desaturated, painterly, watercolor wash` to the prompt.
- All images should feel like they belong to the same campaign — same warm cream background tone, same soft directional light, same painterly edge treatment.
- Save as `.jpg` (quality ~85) for photo-like assets, `.png` only for the favicon.
