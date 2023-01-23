# 6 Months Later

A Long-term Product Reliability Review Platform

# Outline

6 Months Later is a web application where various consumer goods are given reliability ratings over longer periods of time (6+ months). Most reviews written these days only cover the product at launch and not how it holds up several months (or years) later. 

This application will use both reviews submitted directly to the platform as well as scraped, aggregated & analyzed reviews from other websites (such as Amazon) to come up with these scores. The goal is to provide consumers with information on how each product & manufacturer holds up over the long term for them to make better informed decisions when buying a product. An example of information we would aggregate is number of iPhone Home Buttons that fail after a year, or how long a specific hard drive lasts.

# Team Members

Ajay Ramachandran

Eric Chen

Guillaume Labasse

# Objectives

Allow users to know which products and companies will continue to perform and be useful over longer periods of time.

## Benefits to Customer

- Increased knowledge of product reliability
- Aggregated reviews visible in one place
- Quick access to information
- Ability to contribute to the score by adding a review

## Key things to accomplish

- Main webapp to view reliability scores
- Camera plugin to scan product UPC barcodes
- Browser extension to view information directly from store websites
- Ability for customers to subscribe to and receive notifications reminding them to review a product after owning it for x number of months/years

## Criteria for Success

- 100 products available on release

# Expected Architecture

The expected architecture will consist of

1. TypeScript Next.js (React) frontend application
2. Typescript Node.js backend for handling the collected data, calculating statistics for the frontend, and facilitating user submissions
3. MongoDB database for data storage
4. Python scraping service that asynchronously fetches data for specific products on request or periodically
5. RabbitMQ queuing service: Queue gets added to when a new product is searched, but data does not exist for it yet. Python scraping service completes the job asynchronously.

# Anticipated Risks

Obtaining high quality and clean data might be a challenge. This can be solved by limiting the scope of product types, and combining products as much as possible into categories to get as much data as possible in one place. We will evaluate this over time.

Scraping while avoiding rate limits will be another challenge. There are many ways to work around these though that we will be able to investigate over time, such as reducing unnecessary requests, and using proxies.

# Legal and Social Issues

Since this application relies on user reviews, ensuring reliability and communicating the ways in which this reliability is verified is important. We can help alleviate these problems by verifying purchases, and having ways to report reviews which seem off, but this will be something we have to keep in mind as the project progresses.

Since we won't have a large enough user-base to have reviews on every product, we also want to use reviews already created on other websites for our own website. Scraping in some cases can be against the terms of service of the specific provider when the data is only accessible when logged in. We will make sure to only use publicly accessible data that is clearly attributed to avoid this issue.

# Initial Plans For Release

Initially, the app will be available as a website. After the initial release, we will work on preparing the browser extensions for release on the Chrome Web Store and the Mozilla Firefox Add-ons store.