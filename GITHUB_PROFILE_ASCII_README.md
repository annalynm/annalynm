# Add a ValidBound ASCII logo to a GitHub profile README

Use this article to display a terminal-style ValidBound logo on a public GitHub profile. The logo appears as ASCII art that types onto the page, followed by a short bio, links, and an optional contribution graph.

This article includes:

- A manual procedure that uses the GitHub website or Git and optional Python scripts
- Ready-to-use prompts for an AI coding chatbot

When you finish, GitHub shows the contents of a public repository named `USERNAME/USERNAME` at the top of `https://github.com/USERNAME`.

## Before you begin

Make sure you have:

- A GitHub account
- The ValidBound speech-bubble logo as a PNG file (transparent or dark background works best)
- Optional: [Python 3](https://www.python.org/) and `pip`, if you want to generate ASCII art and the typing GIF locally
- Optional: [Git](https://git-scm.com/) and [GitHub CLI (`gh`)](https://cli.github.com/), if you prefer the command line

### Brand values used in this article

| Item | Value |
| --- | --- |
| Navy | `#1e3a5f` |
| Dark background | `#0d1117` |
| Accent gold | `#e8a838` |
| Light text | `#e6edf3` |
| Wordmark | ValidBound |

### What you create

| File or element | Purpose |
| --- | --- |
| Public repository `USERNAME/USERNAME` | Hosts the profile README that GitHub displays on your profile |
| `validbound-ascii.txt` | Plain-text ASCII lockup of the bubble mark and ValidBound wordmark |
| `validbound-ascii-typing.gif` | Line-by-line typing animation for the README |
| `README.md` | Profile content: GIF, bio, links, optional graph, and topic tags |

> [!NOTE]
> Prefer a GIF for the typing animation. GitHub often blocks animated SVG behavior when it proxies images.

---

## Manual procedures

### To create the profile README repository

1. Sign in to GitHub.
2. In the upper-right corner, select **+** > **New repository**.
3. In **Repository name**, enter your GitHub username exactly.  
   Example: if your username is `annalynm`, enter `annalynm`.
4. Select **Public**.
5. Select **Add a README file**.
6. Select **Create repository**.

GitHub creates the repository. If a banner indicates that this repository is a special profile repository, the name is correct.

### To convert the logo to ASCII art

Use one of the following methods.

#### Method 1: Use an online converter

1. Open an image-to-ASCII converter in your browser.
2. Upload the ValidBound speech-bubble logo PNG.
3. Set the width to about 40–60 characters for the mark alone. Use a wider width if the image already includes the wordmark.
4. Choose light characters on a dark background so the art matches GitHub dark mode.
5. Copy the ASCII output.
6. Save the text as `validbound-ascii.txt`.

#### Method 2: Use Python locally

1. Open a terminal.
2. Install the required packages:

   ```bash
   python3 -m pip install pillow pyfiglet
   ```

3. Create a file named `make_ascii.py` in the same folder as your logo PNG.
4. Paste the following script into `make_ascii.py`, and then set `MARK` to your logo file name:

   ```python
   from pathlib import Path
   from PIL import Image, ImageOps
   import pyfiglet

   CHARS = " .:-=+*#%@"
   MARK = Path("gradebook-mark-dark-bg.png")  # your bubble mark

   def to_ascii(img_gray, cols, aspect=0.52):
       w, h = img_gray.size
       rows = max(1, int((h / w) * cols * aspect))
       small = img_gray.resize((cols, rows), Image.Resampling.LANCZOS)
       lines = []
       for y in range(rows):
           row = []
           for x in range(cols):
               v = small.getpixel((x, y))
               row.append(CHARS[int((v / 255) * (len(CHARS) - 1))])
           lines.append("".join(row))
       while lines and not lines[0].strip():
           lines.pop(0)
       while lines and not lines[-1].strip():
           lines.pop()
       if lines:
           left = min(len(l) - len(l.lstrip()) for l in lines if l.strip())
           right = min(len(l) - len(l.rstrip()) for l in lines if l.strip())
           lines = [l[left : len(l) - right if right else None].rstrip() for l in lines]
       return lines

   mark = Image.open(MARK).convert("RGBA")
   canvas = Image.new("RGBA", mark.size, (0, 0, 0, 255))
   canvas.alpha_composite(mark)
   gray = ImageOps.autocontrast(ImageOps.grayscale(canvas.convert("RGB")), cutoff=1)
   mark_lines = to_ascii(gray, 40)

   word = pyfiglet.figlet_format("ValidBound", font="slant").rstrip("\n").splitlines()
   while word and not word[-1].strip():
       word.pop()

   lw = max(len(l) for l in mark_lines)
   mark_lines = [l.ljust(lw) for l in mark_lines]
   pad = (len(mark_lines) - len(word)) // 2
   right = [""] * pad + word + [""] * (len(mark_lines) - len(word) - pad)
   lockup = [f"{a}    {b}".rstrip() for a, b in zip(mark_lines, right)]
   while lockup and not lockup[-1].strip():
       lockup.pop()

   Path("validbound-ascii.txt").write_text("\n".join(lockup) + "\n")
   print("\n".join(lockup))
   ```

5. Run the script:

   ```bash
   python3 make_ascii.py
   ```

6. Open `validbound-ascii.txt` and confirm that the speech bubble is readable.
7. If the bubble is hard to read, edit the `cols` value in the script, and then run the script again.

> [!TIP]
> Pair the bubble mark with a figlet-style **ValidBound** wordmark. A thin horizontal wordmark alone is often hard to read as ASCII.

### To create the typing animation GIF

Use one of the following methods. Save the result as `validbound-ascii-typing.gif`.

#### Method 1: Use an online GIF maker

1. Create a sequence of frames in which each frame shows one additional ASCII line.
2. Open a GIF maker, and then import the frames in order.
3. Set the delay for typing frames to about 40–50 milliseconds.
4. Set a longer delay of about 300–400 milliseconds on the final frame if you want a pause.
5. Set the animation to loop forever.
6. Export the file as `validbound-ascii-typing.gif`.

#### Method 2: Use Python locally

1. Confirm that `validbound-ascii.txt` exists from the previous procedure.
2. Create a file named `make_typing_gif.py`.
3. Paste the following script into the file:

   ```python
   from pathlib import Path
   from PIL import Image, ImageDraw, ImageFont

   lines = Path("validbound-ascii.txt").read_text().splitlines()
   try:
       font = ImageFont.truetype("/System/Library/Fonts/Menlo.ttc", 14)  # macOS
   except OSError:
       font = ImageFont.load_default()

   probe = Image.new("RGB", (10, 10))
   d = ImageDraw.Draw(probe)
   bbox = d.textbbox((0, 0), "M", font=font)
   cw, ch = bbox[2] - bbox[0], bbox[3] - bbox[1]
   line_h, pad = ch + 4, 20
   cols = max(len(l) for l in lines)
   W, H = pad * 2 + cols * cw, pad * 2 + len(lines) * line_h
   BG, FG, CURSOR = (13, 17, 23), (230, 237, 243), (232, 168, 56)

   def frame(visible, cursor_row=None):
       img = Image.new("RGB", (W, H), BG)
       draw = ImageDraw.Draw(img)
       y = pad
       for i, line in enumerate(visible):
           draw.text((pad, y), line, font=font, fill=FG)
           if cursor_row == i:
               end = len(line.rstrip())
               cx = pad + end * cw + 2
               draw.rectangle([cx, y + 1, cx + cw, y + ch], fill=CURSOR)
           y += line_h
       return img

   frames, durations = [], []
   for i in range(1, len(lines) + 1):
       frames.append(frame(lines[:i], cursor_row=i - 1))
       durations.append(45)
   for blink in range(10):
       frames.append(frame(lines, cursor_row=len(lines) - 1 if blink % 2 == 0 else None))
       durations.append(350)

   frames[0].save(
       "validbound-ascii-typing.gif",
       save_all=True,
       append_images=frames[1:],
       duration=durations,
       loop=0,
       optimize=True,
       disposal=2,
   )
   print("wrote validbound-ascii-typing.gif")
   ```

4. Run the script:

   ```bash
   python3 make_typing_gif.py
   ```

5. Open `validbound-ascii-typing.gif` and confirm that the ASCII types quickly and then holds.

### To write the profile README

1. Open the profile repository on GitHub.
2. Open `README.md`.
3. Replace the file contents with the following markdown. Replace the placeholders for username, name, bio details, and tags.

   ```markdown
   <p align="left">
     <img src="validbound-ascii-typing.gif" alt="ValidBound ASCII logo typing animation" width="100%" />
   </p>

   ### Anna McClure, Ph.D.
   Founder and speaking coach at **ValidBound LLC** · Creator of **SpeechGradebook**

   [validbound.com](https://www.validbound.com) · [speechgradebook.com](https://www.speechgradebook.com) · Knoxville, TN

   ![Contribution graph](https://github-readme-activity-graph.vercel.app/graph?username=YOUR_USERNAME&bg_color=0d1117&color=c9d1d9&line=e8a838&point=ffffff&area=true&hide_border=true&area_color=e8a838)

   `public-speaking` `coaching` `speech-evaluation` `education` `research` `javascript` `python`
   ```

4. Save your changes, but don't commit yet if you still need to upload the GIF.

### To add the GIF and publish the README

Use one of the following methods.

#### Method 1: Use the GitHub website

1. In the profile repository, select **Add file** > **Upload files**.
2. Upload `validbound-ascii-typing.gif` to the repository root.  
   The GIF must be in the same folder as `README.md`.
3. If you have not already updated `README.md`, open the file, paste the markdown from the previous procedure, and then save it.
4. Select **Commit changes**.
5. Confirm that the commit goes to the default branch, usually **main**.

#### Method 2: Use Git or GitHub CLI

1. Open a terminal in the local clone of the profile repository.
2. Copy `validbound-ascii-typing.gif` and, optionally, `validbound-ascii.txt` into the repository root.
3. Update `README.md` with the markdown from the previous procedure.
4. Run the following commands:

   ```bash
   git add README.md validbound-ascii-typing.gif validbound-ascii.txt
   git commit -m "Add ValidBound ASCII typing profile README"
   git push origin main
   ```

5. If the repository does not exist yet, create and publish it with GitHub CLI. Replace `USERNAME` with your GitHub username:

   ```bash
   gh repo create USERNAME --public --source=. --remote=origin --push
   ```

### To confirm that the README appears on your profile

1. Go to `https://github.com/YOUR_USERNAME`.  
   Open your profile page, not only the repository page.
2. Confirm that the typing GIF, bio, links, and graph appear above popular or pinned repositories.
3. Open the repository README and confirm that the GIF animates there.

### To fix a README that does not appear on the profile

1. Confirm that the repository is **Public**.
2. Confirm that the repository name is exactly `YOUR_USERNAME/YOUR_USERNAME`.
3. Confirm that `README.md` is in the repository root and is not empty.
4. Confirm that the files are on the default branch.
5. While signed in, open the repository page and look for **Share to profile**.
6. If **Share to profile** appears, select it.
7. Go to `https://github.com/YOUR_USERNAME`, and then refresh the page.  
   If needed, open the profile in a private browsing window.

### Optional next steps

- Keep `validbound-ascii.txt` in the repository for reuse.
- Adjust GIF frame delays if you want a faster or slower type-out.
- Pin related public repositories on your profile.
- Add a light-background GIF later if you want a separate light-mode version.

---

## AI chatbot prompts

Use these prompts with an AI coding assistant that can edit files, run terminal commands, and use GitHub. Replace the bracketed placeholders before you send a prompt.

### Master setup prompt

Use this prompt to complete the full setup.

```text
I want a public GitHub profile README with a terminal-style ASCII logo for ValidBound.

Context:
- GitHub username: [YOUR_USERNAME]
- Company: ValidBound LLC
- Logo file path: [PATH_TO_BUBBLE_MARK_PNG]
- Brand navy: #1e3a5f
- Accent gold: #e8a838
- Dark background: #0d1117
- Sites: https://www.validbound.com and https://www.speechgradebook.com
- Bio: [YOUR_BIO]

Do the following:
1. Create or update the public profile repository named exactly [YOUR_USERNAME]/[YOUR_USERNAME].
2. Convert the bubble mark and the word ValidBound into a horizontal ASCII lockup. A figlet-style wordmark is acceptable.
3. Generate an animated GIF that reveals the ASCII line by line in under about one second, holds briefly with a blinking cursor, and loops forever. Prefer GIF over animated SVG because GitHub often blocks SVG animation.
4. Write README.md that embeds the GIF, my bio, site links, a contribution activity graph for my username, and a few topic tags.
5. Commit and push to the default branch.
6. If the README does not appear on https://github.com/[YOUR_USERNAME], tell me the exact steps to use Share to profile.

Do not make the repository private. Ask before any destructive Git operations.
```

### ASCII conversion prompt

Use this prompt if the profile repository already exists.

```text
Using the ValidBound speech-bubble logo at [PATH], generate a horizontal ASCII lockup with the bubble on the left and ValidBound on the right. A slant or figlet wordmark is acceptable. Save validbound-ascii.txt and show a terminal preview. Adjust the character width until the bubble is readable.
```

### Typing GIF prompt

```text
From validbound-ascii.txt, create validbound-ascii-typing.gif with these settings:
- Background: #0d1117
- Text: #e6edf3
- Cursor: #e8a838
- Reveal one ASCII line about every 45 ms
- Hold the final frame with a blinking cursor
- Loop forever
- Keep the file size reasonable for a GitHub README

Then update README.md so the GIF is the hero image.
```

### Profile visibility troubleshooting prompt

```text
My profile README repository [YOUR_USERNAME]/[YOUR_USERNAME] is public and contains a non-empty README.md, but nothing appears on https://github.com/[YOUR_USERNAME]. Diagnose the issue. Check the repository name, visibility, default branch, and whether GitHub requires Share to profile. Give exact UI steps to fix it. Do not delete the repository.
```

### Content update prompt

```text
Edit my GitHub profile README for ValidBound. Keep the ASCII typing GIF. Update the bio to: "[NEW_BIO]". Keep links to validbound.com and speechgradebook.com. Use these topic tags: [LIST]. Commit and push.
```

### Short style-match prompt

```text
Create a polished GitHub profile README in a terminal ASCII style for ValidBound instead of a face portrait. Include a quick ASCII type-on animation, a dark monospace look, a contribution sparkline, a short bio, and topic tags. Use GitHub username [YOUR_USERNAME] and logo file [PATH].
```

---

## Checklist

- [ ] The public repository `USERNAME/USERNAME` exists.
- [ ] `README.md` is in the repository root and contains content.
- [ ] `validbound-ascii-typing.gif` is in the repository root.
- [ ] The GIF animates on the repository README page.
- [ ] The profile page shows the README, or **Share to profile** has been selected.
- [ ] The activity-graph URL uses the correct GitHub username.

## Related content

- [Managing your profile README](https://docs.github.com/en/account-and-profile/how-tos/profile-customization/managing-your-profile-readme)
- [ValidBound brand notes](./BRAND.md)
- Logo assets folder: `validbound/assets/logos/`

## Important facts

- The repository name must match the GitHub username exactly. Matching is case-sensitive.
- Only a public repository can appear as a profile README.
- GitHub displays the README from the default branch.
- The contribution graph URL uses a third-party host. If that host is unavailable, the rest of the README still works.
- Do not put secrets in the profile README.
