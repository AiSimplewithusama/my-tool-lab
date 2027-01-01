# my-tool-lab — How to Use Me

Hi! I'm the toolbelt in this repository.  
I live entirely in your browser. Nothing leaves your computer. No AI, no accounts, no internet needed after you open the page.

Just open `index.html` and click the buttons at the top.  
Each button opens a different tool. Here's exactly how each one works.

---

## Text Diff
**What it does:** Shows you what is different between two pieces of text.  
**How to use it step by step:**
1. Click the **Diff** button at the top.
2. In the left box, paste the first version of your text (the original).
3. In the right box, paste the second version (the one that changed).
4. Click the **Compare** button.
5. Look at the results.  
   - Lines that stayed the same have no mark.  
   - Lines that were removed start with a minus sign (`-`).  
   - Lines that were added start with a plus sign (`+`).

This is useful when you want to see exactly what someone changed in a document or a list.

---

## JSON
**What it does:** Makes messy computer data look neat, or checks if it is written correctly.  
JSON is a way computers store lists and information using curly braces `{}` and square brackets `[]`.  
**How to use it step by step:**
1. Click the **JSON** button.
2. Paste your JSON into the big box.
3. Choose one of these:
   - **Format** — makes it pretty and easy to read with spaces and line breaks.
   - **Minify** — makes it as small as possible (no extra spaces).
   - **Validate** — checks if there are any mistakes. If it is good, it says "Valid JSON". If not, it tells you the error.

---

## Time
**What it does:** Turns computer timestamps into normal dates and times you can read.  
Computers often store time as a big number (called a Unix timestamp).  
**How to use it step by step:**
1. Click the **Time** button.
2. Type either:
   - A number like `1704067200`, or
   - A date like `2024-01-01` or `2024-01-01T00:00:00Z`.
3. Click **Convert**.
4. You will see:
   - The time in your local timezone.
   - The time in UTC (a standard world time).
   - An ISO date.
   - The Unix timestamp again.

---

## Color
**What it does:** Shows you what a color code looks like.  
Colors on computers are often written as codes like `#58a6ff` or `rgb(88,166,255)`.  
**How to use it step by step:**
1. Click the **Color** button.
2. Type a color code in the box.
3. Click **Preview**.
4. A colored box appears so you can see the color. The text below confirms what you typed.

---

## Hash
**What it does:** Turns any text into a unique long fingerprint made of letters and numbers.  
The same text always makes the same fingerprint. Even a tiny change makes a completely different one.  
**How to use it step by step:**
1. Click the **Hash** button.
2. Type or paste the text you want to fingerprint.
3. Choose SHA-256, SHA-384, or SHA-512 (they are just different strengths — SHA-256 is fine for most things).
4. Click **Generate**.
5. Copy the long code that appears. You can use it to check if a file or message has been changed.

---

## Base64
**What it does:** Turns normal text into a special code that computers can safely store or send, or turns that code back into normal text.  
**How to use it step by step:**
1. Click the **Base64** button.
2. Paste your text into the box.
3. Click **Encode** to turn it into Base64.
4. Or paste Base64 code and click **Decode** to turn it back into regular text.
5. If something goes wrong, it will show an error message.

---

## UUID
**What it does:** Makes a unique ID number that almost no one else will ever have.  
These are long codes like `550e8400-e29b-41d4-a716-446655440000`.  
**How to use it step by step:**
1. Click the **UUID** button.
2. Click **Generate UUID v4**.
3. A unique code appears.
4. Click **Copy** if you want to put it on your clipboard so you can paste it somewhere else.

---

## Password
**What it does:** Creates a strong random password that is hard for other people to guess.  
**How to use it step by step:**
1. Click the **Password** button.
2. Set the length (how many characters you want — 16 or more is good).
3. Check the boxes for the kinds of characters you want:
   - Upper = ABC
   - Lower = abc
   - Numbers = 123
   - Symbols = !@#
4. Click **Generate**.
5. Copy the password that appears. Write it down somewhere safe or put it in a password manager. Do not lose it!

---

## Aspect
**What it does:** Helps you figure out video and picture sizes.  
Many videos use ratios like 16:9 (wide) or 9:16 (tall, like phone videos).  
**How to use it step by step:**
1. Click the **Aspect** button.
2. Type a width and a height (for example 1920 and 1080).
3. Click **Calculate**.
4. It shows the simplified ratio, the decimal, and some common sizes you can use.

---

## Counter
**What it does:** Counts characters, words, and lines in your text.  
**How to use it step by step:**
1. Click the **Counter** button.
2. Type or paste your text into the box.
3. The numbers update automatically as you type:
   - Characters (including spaces)
   - Words
   - Lines
   - Characters without spaces

---

## Case
**What it does:** Changes how your text is capitalized.  
**How to use it step by step:**
1. Click the **Case** button.
2. Type or paste your text.
3. Click one of these buttons:
   - **UPPER** — makes everything CAPITAL LETTERS.
   - **lower** — makes everything lowercase.
   - **Title Case** — Makes The First Letter Of Each Word Capital.
   - **Sentence case** — Makes only the first letter of the whole text capital.

---

## Units
**What it does:** Converts numbers from one unit to another (length, weight, or temperature).  
**How to use it step by step:**
1. Click the **Units** button.
2. Type a number in the Value box.
3. Choose what unit you are converting **from**.
4. Choose what unit you want to convert **to**.
5. Click **Convert**.
6. The result appears below.  
   Note: You can only convert within the same type (length to length, weight to weight, or temperature to temperature).

---

## Regex
**What it does:** Tests a special search pattern (called a regular expression) against some text to find matching parts.  
**How to use it step by step:**
1. Click the **Regex** button.
2. In the Pattern box, type your search pattern (example: `\w+@\w+\.\w+` looks for email addresses).
3. Choose flags if you need them:
   - `g` = find all matches (global)
   - `i` = ignore capital/lowercase differences
   - `m` = treat each line separately
   - `s` = let the dot match new lines
4. Paste the text you want to test into the big box.
5. Click **Test**.
6. It shows every match it found, where it started, and any groups inside parentheses.  
   If your pattern has a mistake, it tells you the error.

---

## Theme Button
Click the **Theme** button in the top right corner to switch between dark mode (dark background) and light mode (light background).  
Your choice is remembered the next time you open the page.

---

That's everything!  
Open `index.html` in any web browser and start using the tools.  
No internet needed after the file is on your computer. Everything stays private on your machine.
