To use, click the icon, then click "Scan for video" and select the video you wish to create thumbs for. Then, after pressing "Generate thumbs", the video will scrub through and take a screenshot at the interval you specify.

Put all these files into one folder, enable Developer Mode in Chrome, click 'Load Unpacked' and navigate to the folder.

N.B.

* You can wheel over the button immediatelty to the left of `Clear` and the text saying `…Thumbnails every:…`, to change the interval at which thumbnails are captured.

* This extension will attempt to convert all `<embed>` tags to `<iframe>` tags. Also, play your target video before pressing the browser action button.

* Due to issues with cross-origin access, the target video may not be accessible in the page. So, the extension will allow you to open any iFrames that it could not access; opening these iFrames then working with the opened tabs will lead to better results.

* Due to issues with manifest v3, you should manually reload this extension in `chrome://extensions/` after starting Chrome.

* For the `Scrub through thumbs when…` option, when moving the mouse over the video to scrub, click events cannot be captures whilst the cursor is over the native HTML5 video controls. The following CSS, if injected into a webpage will place a border at the top of that region: ```video::-webkit-media-controls{
   --gradient-steps: hsl(0deg 0% 0%) 0%, hsl(0deg 0% 0% / 0%) 0.4%,   hsl(0deg 0% 100% / 0%) 100%;
}```