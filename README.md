# SWGOH ROTE TB Infographic Cards

A simple toolkit for SWGOH (Star Wars: Galaxy of Heroes) Territory Battle leaders to create and customize snappy infographic cards for TB phase instructions. No coding experience required!

## What Does This Do?

This toolkit provides ready-to-use HTML templates that display Territory Battle instructions as visually appealing cards. You can easily customize the instructions, change planet images, and share the results with your guild on Discord or other chat platforms.

**See examples:** Check the `examples/` folder to see what the finished cards look like!

---

## Quick Start

1. **Edit** an HTML template file in the `templates/` folder
2. **View** the result by opening the HTML file in your web browser
3. **Capture** a screenshot using the Windows Snipping Tool
4. **Share** the image on Discord or your preferred platform

---

## Recommended Tools

### Text Editors (Pick One)
- **Notepad++** (Recommended for beginners) - Free, lightweight, color-codes HTML
  - Download: https://notepad-plus-plus.org/
- **VS Code** - More powerful, great for frequent editing
  - Download: https://code.visualstudio.com/
- **Windows Notepad** - Already on your PC, works fine for simple edits

### Web Browsers (Any Modern Browser)
- Google Chrome
- Mozilla Firefox
- Microsoft Edge

### Screenshot Tools (Built into Windows)
- **Snipping Tool** - Search for "Snipping Tool" in Windows Start menu
- **Snip & Sketch** - Press `Win + Shift + S` for quick capture
- **Print Screen** - Press `PrtScn` key, then paste into Paint or Discord

---

## File Structure

```
swgoh_rote_tb_infographic_cards/
├── templates/              # HTML files you edit
│   ├── swgoh_tb_infographic_template.html
│   ├── swgoh_tb_infographic_template_phase1.html
│   ├── swgoh_tb_infographic_template_phase2.html
│   └── ... (phase3-6)
├── planet_images/          # Planet background images
│   ├── ds1_mustafar.jpg
│   ├── ls1_coruscant.jpg
│   └── ... (more planets)
├── examples/               # Reference images showing finished results
└── README.md              # This file
```

---

## How to Customize Templates

### 1. Changing Instructions in Goal Lists

**What to look for:** Lines that start with `<li class="goal-item">`

**Example:**
```html
<li class="goal-item">
    Complete all ops ASAP
</li>
```

**To change:** Simply replace the text between the tags:
```html
<li class="goal-item">
    Deploy GP in all territories
</li>
```

**To add a new instruction:** Copy an entire `<li>` block and paste it below, then change the text.

**To remove an instruction:** Delete the entire `<li class="goal-item">...</li>` block.

---

### 2. Changing Planet Background Images

**What to look for:** Lines that say `style="background-image: url(...)`

**Example:**
```html
<div class="planet-card dark_side_style" style="background-image: url('../planet_images/ds1_mustafar.jpg');">
```

**To change:** Replace the filename with a different planet image from the `planet_images/` folder:
```html
<div class="planet-card dark_side_style" style="background-image: url('../planet_images/ds2_geonosis.jpg');">
```

**Available planet images:**
- Dark Side: `ds1_mustafar.jpg`, `ds2_geonosis.jpg`, `ds3_dathomir.jpg`, `ds4_haven_class.jpg`, `ds5_malachor.jpg`, `ds6_death_star.jpg`
- Light Side: `ls1_coruscant.jpg`, `ls2_bracca.jpg`, `ls3_kashyyyk.jpg`, `ls4_lothal.jpg`, `ls5_kafrene.jpg`, `ls6_scarif.jpg`
- Mixed: `mix1_corellia.jpg`, `mix2_felucia.jpg`, `mix3_tatooine.jpg`, `mix4_kessel.jpg`, `mix5_vandor.jpg`, `mix6_hoth.jpg`
- Bonus Zones: `bz3_zeffo.jpg`, `bz4_mandalore.jpg`

---

### 3. Changing Planet Names and Star Ratings

**What to look for:** Lines with `<div class="planet-name">`

**Example:**
```html
<div class="planet-name">Mustafar - <span class="star-rating">3⭐</span></div>
```

**To change:**
```html
<div class="planet-name">Geonosis - <span class="star-rating">Preload</span></div>
```

You can use star emojis (⭐) or text like "Preload", "1-3⭐", etc.

---

### 4. Changing Phase Titles and Goals

**What to look for:** The header section with `<div class="title">`

**Example:**
```html
<div class="title">
    Phase 1 Goals - 8-9 ⭐
</div>
```

**To change:**
```html
<div class="title">
    Phase 2 Goals - 14-15 ⭐
</div>
```

---

### 5. Editing General Instructions (Bottom Section)

**What to look for:** The `<div class="general-instructions">` section

**Example instruction:**
```html
<div class="instruction-item">
    <span class="emphasis-text">🎯 Every battle matters:</span> Every battle in this phase helps to guarantee we hit our goal!
</div>
```

**To change:** Just edit the text after the emoji/label.

**To add a new instruction:** Copy an entire `<div class="instruction-item">...</div>` block and modify it.

---

## Step-by-Step Tutorial

### First Time Setup

1. **Download and install Notepad++** (or your preferred text editor)
2. **Locate the templates folder** on your computer
3. **Make a backup** of any template you plan to edit (copy and paste the file)

### Making Your First Edit

1. **Right-click** on a template file (e.g., `swgoh_tb_infographic_template_phase1.html`)
2. Select **"Edit with Notepad++"** (or open with your chosen editor)
3. Use **Ctrl+F** to find text you want to change (e.g., search for "Complete all ops")
4. **Change the text** to your desired instruction
5. **Save the file** (Ctrl+S)

### Viewing Your Changes

1. **Double-click** the HTML file - it should open in your default web browser
2. **Review** the appearance
3. If you need to make more changes:
   - Go back to Notepad++
   - Make edits
   - Save
   - Return to browser and **press F5** to refresh

### Taking a Screenshot

**Option 1: Snipping Tool (Windows 10/11)**
1. Search for "Snipping Tool" in the Start menu
2. Click "New" or press `Ctrl+N`
3. Drag to select the card area in your browser
4. Click the save icon
5. Save as a `.jpg` or `.png` file

**Option 2: Snip & Sketch (Windows 10/11)**
1. Press `Win + Shift + S`
2. Select the "Rectangle" option
3. Drag to capture the card
4. Click the notification to open the snip
5. Save the image

**Option 3: Browser Screenshot (Firefox/Edge)**
- Firefox: Right-click → "Take Screenshot"
- Edge: Right-click → "Web capture"

### Sharing on Discord

1. Open Discord
2. Click the **+** button or paste (`Ctrl+V`) your screenshot
3. Add any additional context
4. Send!

---

## Tips & Best Practices

### Before You Start
- **Always make a backup copy** of templates before editing
- **Start with small changes** to get comfortable with the format
- **Test frequently** - save and view in browser often

### While Editing
- **Use Find & Replace** (Ctrl+H in Notepad++) for bulk changes
- **Watch your formatting** - HTML is picky about opening/closing tags
- **Keep the structure intact** - only change text content unless you know HTML
- **Don't delete quote marks** - they're important for the code to work

### After Editing
- **Check in multiple browsers** if something looks odd
- **Keep your screenshots organized** - name them clearly (e.g., "Phase3_Instructions_v2.jpg")
- **Document your changes** - keep notes about what works for your guild

---

## Troubleshooting

### Images Don't Show Up
**Problem:** Planet background images are missing or broken.

**Solution:**
- Check that the image path uses `../planet_images/` at the start
- Verify the image filename exactly matches a file in the `planet_images/` folder
- Example of correct path: `url('../planet_images/ds1_mustafar.jpg')`

### Formatting Looks Broken
**Problem:** Cards are misaligned, text is outside boxes, or styling is wrong.

**Solution:**
- You may have accidentally deleted a quote mark, bracket, or tag
- **Revert to backup:** Replace your edited file with the backup copy
- **Compare to working file:** Open a template that works and compare the structure
- **Look for common mistakes:**
  - Missing closing tag (e.g., forgot `</li>` or `</div>`)
  - Deleted quote mark in `style="..."`
  - Removed or added extra `<` or `>` characters

### Text is Too Long and Overflows
**Problem:** Your instructions are longer than the card can display nicely.

**Solution:**
- Break long sentences into multiple bullet points
- Use shorter, more concise wording
- Remove less critical instructions
- Consider using abbreviations your guild understands

### Changes Don't Appear in Browser
**Problem:** You saved the file but the browser still shows the old version.

**Solution:**
- **Hard refresh:** Press `Ctrl+F5` or `Ctrl+Shift+R` in the browser
- **Close and reopen** the HTML file
- **Check you saved:** Make sure you actually saved the file (look for unsaved indicator in editor)
- **Check you're viewing the right file:** Ensure the browser opened the file you edited

### Don't Know HTML and Broke Something
**Problem:** You made changes and now things don't work.

**Solution:**
- **Use your backup!** Delete the broken file and rename your backup copy
- **Start over with a fresh template** from the original download
- **Make smaller changes** - edit one thing at a time so you can identify what breaks
- **Copy from a working template** - find a similar section in another template that works and copy its structure

---

## Card Color Themes

The templates use three color-coded themes to match SWGOH's Territory Battle zones:

- **Dark Side (Red)** - Use class `dark_side_style`
  - Red borders and accents
  - Best for: Mustafar, Geonosis, Dathomir, Haven-Class, etc.

- **Light Side (Blue)** - Use class `light_side_style`
  - Blue borders and accents
  - Best for: Coruscant, Bracca, Kashyyyk, Lothal, Zeffo, etc.

- **Mixed (Yellow/Gold)** - Use class `mix_style`
  - Gold borders and accents
  - Best for: Corellia, Felucia, Tatooine, Kessel, Mandalore, etc.

These are automatically set in the templates, but you can change them if needed by editing the `class` in the `<div class="planet-card">` line.

---

## Adding Your Own Planet Images

Want to use custom planet images?

1. **Add image to `planet_images/` folder** - Must be `.jpg` format
2. **Name it clearly** - e.g., `custom_planet_name.jpg`
3. **Update the template** - Change the `url('../planet_images/your_image_name.jpg')`
4. **Recommended image size:** 800x800 pixels or larger for best quality

---

## Advanced Customization

If you're comfortable with HTML/CSS, you can customize:
- Colors (search for hex codes like `#FFD700`, `#ff3333`)
- Font sizes (look for `font-size:` values)
- Card transparency (change `rgba(0, 0, 0, 0.7)` values)
- Border styles and shadows

These are all defined in the `<style>` section at the top of each HTML file.

---

## Need More Help?

- **Check the examples folder** - See what the finished product should look like
- **Compare templates** - Look at how different phases are structured
- **Start simple** - Begin with just changing text, then gradually try more complex edits
- **Practice on a copy** - Make a "test.html" copy to experiment with

---

## Credits

Created for SWGOH guild Territory Battle coordination. Feel free to modify and share with your guild!
