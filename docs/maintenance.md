# Maintaining the Seedance video guide

## Source of truth

[Gallery order and media](../data/content-layout.json) ties each case number and slug to a source, a publisher, a category and its media. [The original 2.6 collection](../data/seedance-2-6-manifest.json) also lists the two launch films, which have separate viewing links. Match clips by filename. The collection starts with the two launch films, so its row numbers differ from the gallery. Only the first 17 gallery entries use this collection. For a community entry, check the original post and its attachments. Preserve the publishing account and the UTC date of the post.

The English [guide](../README.md) and [case pages](../usecases/tianxia.md) carry the viewing notes. Use the same slug in every language. Keep earlier editions in [the archive](../use-cases/README.md).

## Case format

- Keep each existing `case-N` anchor stable. Check the category totals and all return links when adding a case.
- Link the animated preview and title to the Seedance 2.6 model page on EvoLink. Keep a separate ▶ Video link below the title for the full clip, viewing notes and source in the reader’s language.
- On the detail page, link the title to the source and name the publishing account. Credit any identified filmmaker or studio separately. Give the publication date, type, one viewing cue and a short description of what the camera shows.
- Link both the poster and the play label to the complete video. Each case has an animated GIF on R2. Give every clip its own JPEG poster and MP4. Keep any accompanying stills on the same page. The shared-r2 banner uses the poster for `hua-long-ji` in every language.
- Quote the author’s wording exactly and link to the post or reply. Label excerpts, individual shot instructions and suggested alternatives. A description of the action belongs in the viewing notes.

## Update checklist

1. Confirm the source, credit, date and media match. Check both manifests for an existing entry.
2. Update the English case first. Then update de, es, fr, ja, ko, pt, ru, tr, zh-CN and zh-TW. Translate the title, viewing cue, description, navigation and video labels.
3. Check the category counts, preview links, detail page and return anchor in every language. Keep model links on the matching Seedance version.
4. Test narrow and wide screens on GitHub. Watch each changed preview and play the corresponding full clip with sound. Compare the first and last shots to the source.
5. For an older example, match the prompt and the input and output roles before replacing a media link. Keep a translated variation distinct from the original result.
6. Record reader-visible changes in the [update log](update-log.md).

## Validation commands

From the repository root, check the staged patch, parse the manifest and confirm that every gallery entry has its own page and return link.

```sh
git diff --cached --check
python3 -m json.tool data/content-layout.json > /dev/null
python3 - <<'PY'
import json
from pathlib import Path

cases = json.loads(Path("data/content-layout.json").read_text())["cases"]
assert len({case["slug"] for case in cases}) == len(cases)
readmes = sorted(Path(".").glob("README*.md"))
assert len(readmes) == 11
for readme in readmes:
    locale = readme.stem.removeprefix("README_") if readme.stem != "README" else ""
    page = readme.read_text()
    for number, case in enumerate(cases, 1):
        assert case["number"] == number
        path = Path("usecases") / locale / (case["slug"] + ".md")
        assert str(path) in page and case["preview"] in page
        detail = path.read_text()
        assert f"{readme.name}#case-{number}" in detail
        assert case["source"] in detail
        for video in case["videos"]:
            assert video["playable_video_url"] in detail
            assert video["poster_url"] in detail
print(len(readmes), "languages,", len(cases), "cases")
PY
```
