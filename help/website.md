# How to stop AI from training on your website

[Back to the start](../README.md)

## Your site is on a website builder

There is a switch. No technical work needed: [Squarespace](../services/creators.md#squarespace) · [Wix](../services/creators.md#wix) · [WordPress.com](../services/creators.md#wordpresscom) · [Substack](../services/creators.md#substack) · [Medium](../services/creators.md#medium) · [Tumblr](../services/social.md#tumblr)

## You run the site yourself

Put this text into the file `robots.txt` at the top of your site. If you already have that file, add it at the end.

```text
User-agent: GPTBot
Disallow: /

User-agent: ClaudeBot
Disallow: /

User-agent: Google-Extended
Disallow: /

User-agent: Applebot-Extended
Disallow: /

User-agent: CCBot
Disallow: /
```

| Name | Who it is | What changes |
|---|---|---|
| GPTBot | [OpenAI](https://developers.openai.com/api/docs/bots) | Your pages are kept out of training. ChatGPT search uses another bot |
| ClaudeBot | [Anthropic](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) | Your future pages are kept out of training |
| Google-Extended | [Google](https://developers.google.com/search/docs/crawling-indexing/google-common-crawlers) | A signal about AI use. Google still visits your site for Search |
| Applebot-Extended | [Apple](https://support.apple.com/en-us/119829) | Your pages are kept out of training. You still show up in Siri, Safari and Spotlight |
| CCBot | [Common Crawl](https://commoncrawl.org/ccbot) | This free web archive no longer visits you |

A longer list that people keep up to date: [ai.robots.txt](https://github.com/ai-robots-txt/ai.robots.txt).

## Good to know

- **It is a request.** Honest companies follow it. Others may ignore it. To really block them you need a firewall or your hosting company.
- **It is not backwards.** Copies made before stay where they are.
- **Do it for each subdomain.** `blog.example.com` and `shop.example.com` need their own file.
- **Google plans a new way** to say no to AI training in early 2027. Look at its page again then.
