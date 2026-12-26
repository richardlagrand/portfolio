---
title: Stockopoly
description: A free stock market game for teens — $100,000 of virtual money, real companies and real prices, with short lessons and quizzes that count as much as the return.
date: 2026-12-02
techStack:
  - Next.js
  - TypeScript
  - Prisma
  - PostgreSQL
  - Tailwind CSS
  - Resend
  - Vercel Cron
heroImage: ../../assets/projects/project_stockopoly.jpeg
link: https://stockopoly.co
featured: true
inProgress: true
---
## The brief

This one I wrote for myself, as a parent. A handful of teenagers, three months, $100,000 of virtual money each, and one question: can you learn to invest by doing it, before it costs anything?

The first version was deliberately small. The trading would happen in an existing third-party simulator; my site would only do the parts around it — sign-up, a new lesson every two weeks, a quiz per lesson, a leaderboard, and the emails that keep it all moving. No passwords, no CMS, almost no personal data. It was built and live in a weekend, in time for the first day of the game.

## The people

Teens of 14 to 18, and their parents. Most of them open it on a phone, none of them asked for homework, and all of them have better things to do. So the site has to earn every visit: a dark trading-app look instead of a school worksheet, numbers in green and red, and a leaderboard that is the best-looking thing on the page.

The scoring is the pedagogy. A player's total is **half investment return, half quiz score**. A lucky all-in bet on one share can win the return column, but not the game — and the lessons steer the same way: diversification, costs, and your own biases, rather than chart tricks to beat the market.

![The Stockopoly standings for teens, ranked on a score that is half return and half quizzes](src/assets/projects/stockopoly/standings.jpg)

## The quirk that became the project

Three weeks in, the numbers were plain. Seven players had signed up. Two had actually traded. Eleven reminder emails had not moved the other five.

The lessons weren't the problem and neither was the game. The problem was the **second site**: a second account, a username that had to match, a game to look up by name, a password, and then picking the right game from a list. Every one of those steps was a place to give up, and they all sat between "I signed up" and "I bought my first share".

So the small app around a simulator turned into the simulator.

## What that meant in the code

A trading engine sounds like the hard part. It isn't; the hard part is being the one who is now responsible when a sum is wrong.

- **A ledger, not balances.** Cash and holdings are never edited. They are worked out from fills and ledger lines, so a correction is a new line with a reason, and any question about an old trade can still be answered.
- **Nobody trades on news the engine hasn't seen.** Prices are deliberately delayed. A market order fills at the price of the minute it was placed, once that minute is old enough; limit, stop, stop-limit and trailing-stop orders fill when a minute's high or low crosses them. A scheduled job works through the waiting orders every few minutes while the US market is open.
- **The engine doesn't know where prices come from.** It asks a price source and stores every answer. A second source can take over without touching a trade already made.
- **Rules belong to the game, not the code.** Commission, trades per day, the most a player may hold in one share, interest on cash, which order types exist — the organiser sets them per game, and every change is kept with its date. Orders already waiting keep the rules they were placed under.
- **The boring corporate events.** Dividends are credited as cash; share splits adjust holdings and waiting orders, because an unhandled split looks exactly like losing half your money.
- **The money maths is plain functions with tests.** The trading rules have no database or network in them, so they can be checked on their own.

Identity stayed as light as it started: a personal link that sets a cookie on that device, no password to forget. Emails go out from one daily job that is safe to run twice, because the log of what was sent has a uniqueness rule on it rather than a hope.

Around the engine sits what a teenager actually sees: a share card with a chart and the company's facts, a research page with a market map and a screener, three levels of how much the trading screens show, missions for the first steps, and an explanation behind every term. The whole site, lessons and emails included, runs in English and Spanish.

![The market map, where each block is a company sized by its value, next to the share card for one company with its price, chart and company value](src/assets/projects/stockopoly/market-map-and-share-card.jpg)

## Where it stands

Live, with the first game running until early March 2027. The players have been moved from the external simulator onto the site, and the leaderboard now fills itself after each market close instead of waiting for me to upload a file.

The question that matters next is the one that started the rebuild: with the second site gone, do the players who signed up and never traded finally place a first order?
