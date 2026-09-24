# 🧪 Frontend Take-Home Assignment (Shopify Data)

Thanks for taking the time to complete this exercise!

This assignment is designed to reflect real-world AI-assisted engineering work while respecting your time.

## ⏱ Timebox (Important)

⏰ Please spend no more than 1 hour total.

You are encouraged to use AI coding tools (Claude, ChatGPT, Copilot, etc.). The hour includes your implementation and short write-up. Prioritize a usable core flow, and stop when the hour is up. Partial solutions are totally acceptable.

## 🎯 Goal

Build a small product discovery UI that combines:

- Public ecommerce product data (from a Shopify store)

- Basic search/filtering

- A simple recommendation, which can be mocked

Focus on helping a shopper browse and understand their options. We care about your frontend decisions and how you work as much as what you build. Use any frontend framework you are comfortable with.

## 🌐 Data Source (Public Shopify Product Catalog)

Please use a public Shopify store product feed, which is often available at:

`https://STORE_DOMAIN/products.json`


You may choose any public Shopify store you like. Here are a few examples you can use:

https://allbirds.com/products.json

https://kith.com/products.json

https://gymshark.com/products.json

https://sterlingbyusic.com/products.json

https://ugmonk.com/products.json

Note: Some stores may paginate, rate-limit, or return lots of data. The first page / first N products is enough. A downloaded JSON file is fine. If access or CORS issues take more than a few minutes, use a small local sample with product names, images, and prices, and note the substitution. No backend is required.

## 🧩 Problem Statement

You are building a simple product search + recommendation widget.

### Core flow

1. Your app loads products from the Shopify feed or a local file.
2. The shopper browses products and enters a search query (basic substring matching is fine).
3. The shopper can request a recommendation based on up to 3 matching products.
4. Your app displays one suggested product with a short reason.

An asynchronous mock function that picks from the supplied products and returns a canned reason is encouraged. A real LLM call is optional and earns no extra credit. Spend your time on the interface and its behavior.

## 🛠 Requirements

Prioritize these in order:

1. **A working browser UI:** load products and support search. Show product names, images, and prices in a readable layout.
2. **Usable interactions:** make loading, no matches, and failures understandable, with a way to retry failed operations. Keep recommendations consistent with the current search; clear or update them when the search changes.
3. **Thoughtful presentation:** make the main flow work on phone and desktop widths, with labeled controls, keyboard access, and visible focus. Choose your own layout and visual style.
4. **The simple recommendation flow** described above.

You do not need to:

- Handle pagination perfectly or optimize search
- Add authentication, checkout, or persistence
- Build a backend or deploy the app
- Create a production-ready or pixel-perfect design

## 🤖 AI Tool Usage & Notes

You are explicitly encouraged to use AI coding tools.

Please include a short `NOTES.md` (bullets are fine) explaining:

- Which tools you used and one representative prompt
- One AI-generated suggestion you checked, changed, or rejected, and why
- One UI decision you made and the tradeoff behind it
- How you checked the main flow and edge cases; manual checks are fine
- What remains unfinished and approximately how long you spent

## 🔎 Short Debugging Question

Reserve about five minutes of your hour for this question. You do not need to add this code to your app or implement a fix. AI tools are allowed here too.

Imagine this handler runs whenever a shopper requests a recommendation:

```js
async function recommend(products) {
  setLoading(true);
  try {
    const result = await getRecommendation(products);
    setRecommendation(result);
  } finally {
    setLoading(false);
  }
}
```

The shopper requests a recommendation for search A, then changes the search and requests one for B. B finishes first, but when A finishes, the UI shows A's recommendation.

In a few sentences in `NOTES.md`, explain why this happens, how you would fix it, and how you would verify the fix. What could also go wrong with the loading indicator when requests overlap?

## ✨ If You Have Time Left

Refine or check the core experience before adding features. Price sorting or a simple product filter is optional; neither is expected for a strong submission.

## 📤 Submission Instructions

Please submit:

- Your code (GitHub repo link or zip)
- Your notes, including the debugging answer
- Simple run instructions

Partial solutions are completely acceptable.

## 🧠 What We’re Evaluating

We evaluate the quality of the core experience and your decisions, not the number of extra features.

We care about:

- Clear visual hierarchy and usable interactions
- Frontend fundamentals: state handling, responsiveness, and accessibility
- Understandable code and sensible scope for one hour
- Debugging reasoning and verification of AI output
- Clear communication about decisions and unfinished work

## 💬 Final Note

Respect the timebox. A focused implementation with clear notes gives us plenty to discuss.

We’re excited to see how you approach it!
