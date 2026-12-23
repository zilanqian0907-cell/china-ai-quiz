# China AI Quiz 2027

**How well do you know Chinese AI companies?**

A five-question guessing quiz by [Cheryl Wu](https://x.com/cherylwoooo) and [Zilan Qian](https://x.com/ZilanQian). Estimate how DeepSeek, Z.ai and Moonshot AI compare with OpenAI and Anthropic, uncover the reported figures and sources, then discover your score and ranking.

![China AI Quiz 2027 preview](card.png)

## Play the quiz

Open `index.html` in a browser, or publish this repository as a static website. No build step, dependencies or server-side code are needed. The quiz uses Archivo (with system-font fallbacks if the Google Fonts stylesheet is unavailable).

An exact guess earns 100 points. The score falls logarithmically to zero when an estimate is ten times too high or too low. The ranking appears only after the fifth question.

## Publish on GitHub Pages

1. Upload all five files from the ZIP to the repository root (including the hidden `.nojekyll` file).
2. In **Settings → Pages**, deploy from the `main` branch and `/ (root)` folder.
3. Once deployed, use the Pages URL as your public quiz link. The free GitHub plan requires a public repository for Pages.
4. For reliable social previews, replace the two `card.png` values in the `og:image` and `twitter:image` meta tags at the top of `index.html` with the absolute URL of your deployed image, for example `https://YOUR-USERNAME.github.io/YOUR-REPO/card.png`.

The quiz retains the original draft's no-index setting; remove the robots metadata from `index.html` if you want search engines to index the published page. This setting is not an access restriction.

## Answers and sources

**Spoilers below.** These approximate figures are retained from the original draft and were not independently updated or fact-checked in this design revision.

| Question | US company | Chinese company | Approximate gap |
|---|---|---|---:|
| Employees | Anthropic, 5,300 (Sep 2026) | DeepSeek, 400 (Jun 2026, estimate) | 13× |
| Computing power | OpenAI, 1.8 million chips (end-2026 projection) | DeepSeek, 35,000 chips (end-2026 projection) | 50× |
| Staff cost per employee, per year | Anthropic, $3.62 million | Z.ai, $195,000 | 19× |
| Annualized revenue | OpenAI, $50 billion | Moonshot AI, $1 billion | 50× |
| Investor funding | Anthropic, $259 billion | Z.ai, at least $10.9 billion | 24× |

The answer screens contain source links and explanatory notes, including measurement caveats and estimates. The original research and draft are in [CherylWu3/rsi-quiz-china](https://github.com/CherylWu3/rsi-quiz-china).

## Files

- `index.html` — complete quiz: HTML, CSS, JavaScript, inline vector logos, question data (`Q`), sources, scoring and results.
- `card.html` — editable source for the social-sharing preview image.
- `card.png` — 1200 × 630 social-sharing preview rendered from the card's vector artwork.
- `.nojekyll` — tells GitHub Pages to publish the static files as-is.
- `README.md` — project overview and publication instructions.

To update the share graphic, edit `card.html` and take a screenshot at a 1200 × 630 browser viewport with device scale factor 1 (make sure Archivo has finished loading).

The quiz is client-side and does not submit guesses or scores to a backend. The answers can be found by inspecting the website source. Logos belong to their respective owners; see the embedded Lobe Icons MIT license in the HTML files.
