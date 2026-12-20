# Fastmail Light Message Pane

I personally use the web interface for Fastmail and as much as
I love dark mode, reading some messages with a dark pane in the 
message body wasn't much fun. This is a Chrome plugin I put 
together with help from Claude Code that simply overrides the
message pane to a light background.

Keeps the email body light while Fastmail is in dark mode.
Fastmail is a great email provider, and their web interface is 
slick and easy, but when dark mode is turned on, email content
panes are locked to dark background, making some emails hard
to read. This plugin keeps reading panes with a light background.

## Compatibility
Since this is a side project for my own use, this has only been
tested in Brave (Chromium based browser) v. 1.101.67, but since
it's simply a style override, should work fine on any browser
that supports Chrome plugins.

## Install
1. Open `chrome://extensions` and turn on **Developer mode**.
2. Click **Load unpacked** and pick the `extension` folder with all files.
3. Reload Fastmail.

## How it Works
- No JavaScript, so it can't read, change or send your mail.
- No `permissions` or `host_permissions` in the manifest.
- It runs on `https://app.fastmail.com/*` only.
- It injects one stylesheet, `light-message.css`.

## Modifications
If Fastmail changes their CSS styles for dark mode, changes may need
to be made to the style sheet.

## AI Disclosure
Written with help by Claude Code.

## LICENSE
Permission is hereby granted, free of charge, to any person obtaining
a copy of this software and associated documentation files (the “Software”),
to deal in the Software without restriction, including without limitation the
rights to use, copy, modify, merge, publish, distribute, sublicense, and/or
sell copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included
in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS
OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN
CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

