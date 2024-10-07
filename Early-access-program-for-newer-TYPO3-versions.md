## :honeybee: What is this all about?

Maintaining this extension is a lot of work. I did a significant part of that unpaid, but that is not sustainable in the long run.

Particularly, making the extension compatible with new TYPO3 LTS version is a tremendous effort, usually around 10k€ work per TYPO3 LTS version. Finding customers to pay for the whole amount (or two for half of it) via crowdfunding also turned out to be not sustainable. This also lead to compatibility with new TYPO3 LTS versions for this extension coming really late.

I want to change that: I have create a version of this extension that is **compatible with TYPO3 12LTS**. This version is available in a **private GitHub repository** to those who take part in the **early access program**.

## :chart_with_upwards_trend: Current state of financing the 12LTS-compatible version

![0%](https://progress-bar.xyz/0?0€)

0€ of 10000€ (last updated 2024-10-07)

## :key: How does this work?

### What you do

1. You select one of the early access tiers.
2. You either write me an email with the tier you've chosen and your billing address (which means that you'll get the invoices from me)
3. or you select the corresponding tier on my [GitHub sponsoring page](https://github.com/sponsors/oliverklee) (which means that you'll get the invoices from GitHub)
4. You then email me the GitHub account with which you'd like to get access to the early-access version.
5. After I've granted that account access to the private repository, you can add the lines show below to your `composer.json` to use the early-access version.
6. If you decide that you'd like to cancel your access, you cancel your GitHub sponsoring or write me an email.

```json
"require": {
  "oliverklee/seminars": "dev-early-access",
},
"repositories": [
  {
    "type": "vcs",
    "url": "https://github.com/oliverklee/seminars-early-access.git"
  }
],
```

### What I do

- 

## Early access tiers

### :calendar: Monthly

For the monthly tiers, you'll have access for as long as you are subscribed to the corresponding tier.

### :moneybag: One-time contributions

