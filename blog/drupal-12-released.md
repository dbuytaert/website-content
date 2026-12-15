---
url: 'https://dri.es/drupal-12-released'
title: 'Drupal 12 released'
author:
  name: 'Dries Buytaert'
  url: 'https://dri.es/about'
date: '2026-12-12T05:07:45-05:00'
license: 'https://creativecommons.org/licenses/by/4.0/'
type: blog
summary: 'Drupal 12 is out with its biggest performance gains in a decade, Argon2id password hashing, Drush commands in core, Symfony 8.2 support, and much more.'
tags:
  - Drupal
discussions:
  - { platform: LinkedIn, url: 'https://www.linkedin.com/feed/update/urn:li:activity:7537470681328828416/' }
published: true
featured: false
id: 6571
---

# Drupal 12 released

Yesterday, we released [Drupal 12](https://new.drupal.org/about/12)!

Drupal 12 delivers our biggest performance gains in a decade. When the cache is empty, Drupal 12 can serve a page with fewer than half the database queries Drupal 11.0 needed.

Our password protections have to keep up as attackers get access to faster hardware. Drupal 12 now uses [Argon2id for password hashing](https://dri.es/drupal-12-switches-to-argon2id) by default. Drupal upgrades each user's password hash the next time they sign in.

As we automate more of the work of running a site, good command-line tools matter more and more. Drupal has been lucky to have [Drush](https://www.drush.org/) for many years. It's a contributed project you install separately. We've started [bringing Drush commands into Core](https://weitzman.github.io/blog/drush-15), so you can now rebuild caches and install modules with Drupal's built-in `dr` CLI tool.

Drupal 12 also runs on [Symfony 8.2](https://symfony.com/blog/symfony-8-2-0-released), which came out just two weeks ago. If you write Drupal modules, you can take advantage of Symfony's latest improvements, too.

In 2022, [we set out to make Drupal Core smaller](https://dri.es/a-plan-for-drupal-11). For Drupal 12, we moved nine modules and three themes into separate projects.

Over the past 25 years, [almost everything about Drupal has changed](https://dri.es/25-years-of-drupal-what-i-have-learned). What hasn't changed is our belief that we can build something better together than any of us could build alone.

Since [we released Drupal 11](https://dri.es/drupal-11-released) a little over two years ago, more than 2,800 people and 630 organizations have contributed to Drupal Core. Together, you made Drupal Core smaller, faster, and more secure while giving developers more to build with. *Thank you!*

After 25 years, what excites me most about Drupal isn't what we've built. It's what we haven't built yet. Exciting times!

PS: Follow the discussion on [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7537470681328828416/).
