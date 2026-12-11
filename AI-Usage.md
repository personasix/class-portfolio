# AI Usage Documentation

## Tools Used

- [ChatGPT (OpenAI)](https://chatgpt.com/)
- [GitHub Copilot Agent](https://github.com/features/copilot) through GitHub Codespaces

## Original Development

I wrote the original HTML and CSS for my portfolio website myself. The visual identity, color palette, layout, and overall design direction were my own decisions. I used AI throughout the development process to help me understand unfamiliar concepts, implement additional features, and troubleshoot issues.

## Dark Mode

I used GitHub Copilot Agent to generate a dark mode feature for my website. I instructed Copilot to maintain my existing HTML structure and keep the dark mode styling consistent with the visual identity of my website.

I tested the feature across my pages to ensure that it worked properly and maintained readability in both light and dark mode.

## JavaScript

I used AI to assist with writing and implementing JavaScript for my website. I also asked AI to explain how the JavaScript worked, what its functions did, and how it contributed to the functionality of my website.

## HTML and CSS Assistance

I used ChatGPT to help me understand HTML and CSS concepts that I was unfamiliar with or needed clarification on. This included:

- Embedding YouTube videos.
- Creating hyperlinks.
- Understanding responsive layouts and media queries.
- Troubleshooting HTML and CSS errors.
- Styling image attribution links consistently across light and dark mode.

## Accessibility and Performance

I used ChatGPT to help interpret my Google PageSpeed Insights and Lighthouse scores. AI helped me understand performance metrics, identify potential causes of layout shifts, and explore ways to improve my website's performance and accessibility.

I independently tested my website using Lighthouse, the W3C HTML and CSS validators, keyboard navigation, and responsive layouts. My final Lighthouse tests achieved scores of 100 in all four categories.

## Case Study Development

I used ChatGPT to help organize, proofread, and refine the presentation of my two case studies. The projects, personal experiences, creative processes, Figma designs, and reflections presented in these case studies are based on my own work.

AI also assisted with formatting image credits and reviewing my portfolio against the assignment rubric.

## Reflection

I used AI as both a development assistant and a learning resource throughout this project. Rather than having AI generate my entire portfolio, I used it to build upon my original work, understand technical concepts, and implement features that I was less familiar with.

I reviewed and tested the functionality of my website myself and made the final decisions regarding its design, content, and presentation.

## AI Prompt Documentation

Some of my original AI conversations are no longer available. The following prompt summaries are reconstructed from my recollection of how I used ChatGPT and GitHub Copilot Agent throughout the development process. They represent the purpose and nature of my requests rather than exact quotations.

GitHub Copilot Agent => I gave it a prompt to implement a dark mode while preserving my existing HTML and design. => It added a color theme toggler and created a dark mode color palette while preserving any HTML and css code implemented prior.

ChatGPT => Explain how to implement JS and how it works => gave me a thorough explanation on how to implement JavaScript and anything confusing that I found while reading through the documentation given to us by Dr. Jeff.

ChatGPT => How can I embed a YouTube video? => it provided me help with how to embed a YouTube video, troubleshoot the errors I had along the way and finally got it working.

ChatGPT => Help me understand and process my PageSpeed Insight Scores => saw my PageSpeed report and helped deduct that the YouTube embed was tracking cookies, showed me how to get rid of that and also that my images needed to be given proper dimensions so that my website would load in the images faster.

i gave it an image of my best practices score because it was marked as a 77 and I didn't know how to get rid of the cookies being tracked on my embed.

I can already see a likely culprit for several of your Lighthouse issues: the embedded YouTube video on your homepage. Fortunately, these issues should be fixable without changing your visual design.
1. Fix the Best Practices score (77)
Both of the failed audits shown in your second screenshot originate from your YouTube embed.
- Uses third-party cookies — 4 cookies found.
- Issues logged in Chrome DevTools — YouTube cookies.
YouTube offers a privacy-enhanced embedding option that may resolve these issues.

In your homepage HTML, find:
src="https://www.youtube.com/embed/iQftgHj2QNs"


Replace it with:
src="https://www.youtube-nocookie.com/embed/iQftgHj2QNs"


Also, add this attribute to your iframe if it isn't already there:
loading="lazy"


This retains your embedded video while allowing the browser to defer loading it until it's near the viewport.

If the cookie warnings persist, we can implement a click-to-load video player instead.
2. Improve performance
Your actual loading metrics are already pretty good.
First Contentful Paint

0.9 s

Largest Contentful Paint

0.9 s

Total Blocking Time

180 ms

Speed Index

2.7 s

Cumulative Layout Shift

0.108


Your Cumulative Layout Shift (CLS) is slightly above the recommended maximum of 0.1.

Lighthouse also identified these optimization opportunities:
Issue	Estimated savings
Improve image delivery	822 KiB
Reduce unused JavaScript	588 KiB
Reduce unused CSS	113 KiB
Efficient cache lifetimes	12 KiB
Render-blocking requests	140 ms

Much of that unused JavaScript and CSS may come from YouTube rather than your own code. Don't start deleting your CSS or JavaScript based on these warnings alone.
3. Add explicit image dimensions
Lighthouse is also reporting that your images don't have explicit width and height attributes.

For example, instead of:
<img src="thumbnail.webp" alt="Video thumbnail">


Use:
<img
    src="thumbnail.webp"
    alt="Video thumbnail"
    width="1280"
    height="720"
>


Use the actual dimensions of each image rather than copying these example numbers.

Your responsive CSS can still control how large the images appear on screen. These attributes help the browser reserve space before images load, potentially reducing layout shift.
What I'd do first
1. Change the YouTube embed to youtube-nocookie.com.
2. Add lazy loading to the iframe.
3. Redeploy to Netlify.
4. Run PageSpeed Insights again.
Let's make those two small HTML changes before touching anything else, so we can isolate their impact.

I can't see your overall Performance, Accessibility, or SEO scores in these screenshots, so we'll need those from your next test as well.

ChatGPT => Help organize and refine my case studies => gave me some CSS to help align my boxes on my homepage, helped better display and organize all of my information as well as suggesting more information to highlight like my video statistics.

