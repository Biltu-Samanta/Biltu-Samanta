name: Auto-Update Profile README

on:
  workflow_dispatch:
  schedule:
    - cron: "0 0 * * *"
  push:
    paths-ignore:
      - "README.md"

permissions:
  contents: write

concurrency:
  group: update-readme-${{ github.ref }}
  cancel-in-progress: false

jobs:
  update-readme:
    if: github.actor != 'github-actions[bot]'
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Generate README.md for repo owner
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          REPO_OWNER: ${{ github.repository_owner }}
        run: |
          python3 - << 'EOF'
          import html
          import json
          import os
          import urllib.parse
          import urllib.request
          from collections import Counter

          owner = os.environ["REPO_OWNER"]
          token = os.environ.get("GITHUB_TOKEN", "")
          u = urllib.parse.quote(owner, safe="")

          def fetch_json(url):
              headers = {
                  "Accept": "application/vnd.github+json",
                  "User-Agent": "github-profile-readme-updater",
              }
              if token:
                  headers["Authorization"] = f"Bearer {token}"
              req = urllib.request.Request(url, headers=headers)
              with urllib.request.urlopen(req, timeout=20) as resp:
                  return json.loads(resp.read().decode("utf-8"))

          def clean(text):
              return html.escape(" ".join((text or "").split()), quote=False)

          def normalize_url(url):
              url = (url or "").strip()
              if not url:
                  return ""
              lower = url.lower()
              if lower.startswith(("http://", "https://")):
                  return url
              if "://" in url:
                  return ""
              return f"https://{url}"

          user = fetch_json(f"https://api.github.com/users/{u}")
          repos = []
          for page in range(1, 6):
              batch = fetch_json(
                  f"https://api.github.com/users/{u}/repos?per_page=100&page={page}&type=owner&sort=pushed"
              )
              if not batch:
                  break
              repos.extend(batch)
              if len(batch) < 100:
                  break

          display_name = clean(user.get("name")) or clean(owner)
          bio = clean(user.get("bio"))
          location = clean(user.get("location"))
          company = clean(user.get("company"))
          blog = normalize_url(user.get("blog"))
          twitter = " ".join((user.get("twitter_username") or "").split()).lstrip("@")

          candidate_repos = [
              r for r in repos if r.get("name", "").lower() != owner.lower()
          ]
          own_repos = [
              r for r in candidate_repos if not r.get("fork") and not r.get("archived")
          ]
          fallback_repos = [r for r in candidate_repos if r not in own_repos]

          sort_key = lambda r: (
              r.get("stargazers_count", 0),
              r.get("forks_count", 0),
              r.get("pushed_at") or "",
          )
          top_repos = (
              sorted(own_repos, key=sort_key, reverse=True)
              + sorted(fallback_repos, key=sort_key, reverse=True)
          )[:4]

          recent_pool = own_repos if own_repos else candidate_repos
          latest_repo = (
              max(recent_pool, key=lambda r: r.get("pushed_at") or "")
              if recent_pool
              else None
          )

          lang_counts = Counter(
              r.get("language")
              for r in (own_repos or candidate_repos)
              if r.get("language")
          )
          top_langs = [clean(lang) for lang, _ in lang_counts.most_common(5)]

          studio_caption = (
              f"My pixel studio in {location}. The monitor scrolls my recent commits."
              if location
              else "My pixel studio. The monitor scrolls my recent commits."
          )

          lines = [
              f'<a href="https://github.com/{u}"><picture>',
              f'  <source media="(prefers-color-scheme: light)" srcset="https://www.gitskins.com/api/section/pixel-room?username={u}&mode=light" />',
              f'  <img src="https://www.gitskins.com/api/section/pixel-room?username={u}&mode=dark" width="100%" alt="{html.escape(owner, quote=True)}\'s pixel studio" />',
              "</picture></a>",
              "",
              f"<sub>{studio_caption}</sub>",
              "",
              "<picture>",
              f'  <source media="(prefers-color-scheme: light)" srcset="https://www.gitskins.com/api/section/pixel-header?username={u}&title=%3E+About&mode=light" />',
              f'  <img src="https://www.gitskins.com/api/section/pixel-header?username={u}&title=%3E+About&mode=dark" width="100%" alt="About" />',
              "</picture>",
              "",
          ]

          if bio:
              lines.append(f"**{display_name}** — {bio}")
          elif location:
              lines.append(f"**{display_name}** — Developer in {location}.")
          else:
              lines.append(f"Hi, I'm **{display_name}** (`@{clean(owner)}`).")
          lines.append("")

          if latest_repo:
              desc = clean(latest_repo.get("description"))
              suffix = f" — {desc}" if desc else ""
              lines.append(
                  f"- **Building now:** [{clean(latest_repo['name'])}]({latest_repo['html_url']}){suffix}"
              )
          if top_langs:
              lines.append(f"- **Top languages:** {', '.join(top_langs)}")
          if location:
              lines.append(f"- **Location:** {location}")
          if company:
              lines.append(f"- **Company:** {company}")

          links = [f"[GitHub](https://github.com/{u})"]
          if blog:
              links.append(f"[Website]({blog})")
          if twitter:
              links.append(f"[X](https://x.com/{urllib.parse.quote(twitter, safe='')})")
          lines.append(f"- **Find me:** {' · '.join(links)}")

          lines.extend([
              "",
              "<picture>",
              f'  <source media="(prefers-color-scheme: light)" srcset="https://www.gitskins.com/api/section/pixel-hud?username={u}&mode=light" />',
              f'  <img src="https://www.gitskins.com/api/section/pixel-hud?username={u}&mode=dark" width="100%" alt="Commits, pull requests, stars and best streak" />',
              "</picture>",
              "",
              "<picture>",
              f'  <source media="(prefers-color-scheme: light)" srcset="https://www.gitskins.com/api/section/pixel-header?username={u}&title=%3E+Projects&mode=light" />',
              f'  <img src="https://www.gitskins.com/api/section/pixel-header?username={u}&title=%3E+Projects&mode=dark" width="100%" alt="Projects" />',
              "</picture>",
              "",
          ])

          if top_repos:
              cards = []
              for idx, repo in enumerate(top_repos):
                  r_name = repo["name"]
                  r_q = urllib.parse.quote(r_name, safe="")
                  r_desc = " ".join((repo.get("description") or "GitHub repository").split())
                  alt_text = html.escape(f"{r_name}: {r_desc}", quote=True)
                  cards.append(
                      f'<a href="{html.escape(repo["html_url"], quote=True)}"><picture>'
                      f'<source media="(prefers-color-scheme: light)" srcset="https://www.gitskins.com/api/section/pixel-card?username={u}&i={idx}&r={r_q}&mode=light" />'
                      f'<img src="https://www.gitskins.com/api/section/pixel-card?username={u}&i={idx}&r={r_q}&mode=dark" width="49%" alt="{alt_text}" />'
                      "</picture></a>"
                  )
              for row_start in range(0, len(cards), 2):
                  lines.append(" ".join(cards[row_start : row_start + 2]))
              lines.append("")

          lines.extend([
              "<picture>",
              f'  <source media="(prefers-color-scheme: light)" srcset="https://www.gitskins.com/api/section/studio-log?username={u}&mode=light" />',
              f'  <img src="https://www.gitskins.com/api/section/studio-log?username={u}&mode=dark" width="100%" alt="The last 26 weeks of contributions, the streak and the year" />',
              "</picture>",
              "",
              '<sub>Pixel Studio · made with <a href="https://www.gitskins.com/github-profile-readme-generator">GitSkins</a></sub>',
              "",
          ])

          with open("README.md", "w", encoding="utf-8") as f:
              f.write("\n".join(lines))
          EOF

      - name: Commit updated README
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          if [ -n "$(git status --porcelain README.md)" ]; then
            git add README.md
            git commit -m "Update profile README with latest GitHub info"
            git push
          else
            echo "No changes to README.md"
          fi
