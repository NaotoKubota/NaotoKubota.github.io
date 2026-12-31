# Naoto Kubota's home page

Visit <https://naotokubota.github.io/> !

When you edit a page, set `last_modified_at: YYYY-MM-DD` in its front matter.
Posts use their publication date until you set `last_modified_at`.
Add `lang: ja` for a Japanese date label and format.

Easy local server for development:

```bash
docker pull bretfisher/jekyll-serve:stable-20220916052939
cd NaotoKubota.github.io/
docker run -p 4000:4000 -v `pwd`:/site bretfisher/jekyll-serve:stable-20220916052939
```
