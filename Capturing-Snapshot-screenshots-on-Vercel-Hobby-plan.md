### Why I need Snapshot screenshots?

According to the [ERC721 Metadata JSON Schema](https://eips.ethereum.org/EIPS/eip-721), I need an image for every minted NFT. Therefore, I plan to run a service that will take a screenshot of the Snapshot after user clicks on the "Mint" button. The workflow is the following: User clicks on the Mint button, it makes a request to the Next.js API route. The API route calls a screenshot creation service, which puts the screenshot image into AWS S3 and responds to the client with an Image URL.

Sounds very straightforward, but I am using Vercel Hobby plan, which has a [limitation](https://vercel.com/docs/concepts/limits/overview#serverless-function-execution-timeout) of 10 sec for serverless function (API route) invocation.

Is 10 seconds enough? Let's calculate. The screenshot creation service runs on AWS Lambda, which has a "feature" called [cold start](https://khalilstemmler.com/blogs/serverless/5-ways-to-manage-lambda-cold-starts/#:~:text=A%20Lambda%20cold%20start%20occurs,to%20respond%20to%20an%20invocation) that can take a decent amount of time. Second, the screenshot creation service is not a lightweight Node.js app because it needs to run a Chromium browser to visit the Snapshot web page and take the screenshot. Third, the web page's performance and timeouts should be considered. The Snapshot page can have embedded videos, tweets, images, and other "heavy" objects. Therefore, the process of waiting for the page to fully load ([waitForDOMToSettle](https://www.urlbox.io/puppeteer-wait-for-page-load)) can sometimes take more than 10 seconds.

What can I do without moving to the paid plan (too easy :)?

_Sidenote: I have a dedicated Linux server and AWS account with bonuses from [AWS Activate program](https://aws.amazon.com/activate/)_

### First idea. Use a dedicated Linux server for screenshot creation service

Move the screenshot creation service from AWS Lambda to a dedicated Linux server or EC2 instance. It may make the service run faster, but the Snapshot web page's performance will still be a bottleneck. Not an option.

### Second idea. Move Next.js app out from Vercel infrastructure

Move the Next.js app from Vercel to a dedicated Linux server or [EC2 instance](https://gist.github.com/ArcRanges/3d1d95421984c40fffaf3fabc9ea7396). This will fix all issues, but I will need to re-implement all the CD pipelines and set up the environment. It sounds like an "interesting journey," but I am not sure if I want to invest time (and my nervous system) into this right now.

**Update**: As I discovered, there are several projects that can help with this "journey":

- [Next.js serverless component for AWS Lambda@Edge](https://github.com/serverless-nextjs/serverless-next.js)
- [SST](https://github.com/serverless-stack/sst)

### Third idea. Move Next.js app to AWS Amplify

However, as I found out, it [does not fully supports Next.js projects](https://docs.aws.amazon.com/amplify/latest/userguide/ssr-Amplify-support.html). For example, on-demand revalidation will not work, but I need this feature to [dynamically generate](https://nextjs.org/docs/basic-features/data-fetching/incremental-static-regeneration) Snapshots pages after they have been minted. So, this is also not an option.

### Solution

![Snapshot creation diagram](./assets/capturing-snapshot-screenshots-on-vercel-hobby-plan/0-snapshot-screenshot-creation-diagram.png)

What about firing the screenshot creation service from the Next.js API route but not waiting for screenshot creation completion? Instead, I can return to client a screenshot image URL that will be created and uploaded to an S3 bucket later. On the client side, I have a JavaScript Image object with [onError](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/img#image_loading_errors) and onLoad events. Therefore, I can implement retry logic until the image is successfully loaded and the onLoad event is fired. On onError, I will rerender the image component after a certain timeout. At the same time, the screenshot creation service will take a screenshot and put the image into the S3 bucket.

It's pretty simple, requires minimal effort, and works without compromising the Hobby plan boundaries (on my localhost :|).

Here the short video of the process:

[![Watch video](https://i.ytimg.com/vi/iJ0YDFTP7Vc/maxresdefault.jpg)](https://www.youtube.com/watch?v=iJ0YDFTP7Vc "Watch video")
