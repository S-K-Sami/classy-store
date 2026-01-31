# Classy Store
# Description

In this project, the e-commerce functionalities among different organizations are simulated. Three different organizations are considered:
* An e-commerce organization
* A backend product supplier which supplies the required products to the e-commerce organization
* A bank that facilitates transactions between different entities
-------------
**The organizations have the following properties:**
* The e-commerce organization only sells three products.
* These products are supplied by the supplier after their corresponding charges are 
transacted via the bank from the e-commerce organization.
* A user can buy any amount of these three products from the e-commerce website
after making a successful transaction via the bank.
------
**The flow among these entities will be similar to something like this:**
* A user logs in to the e-commerce website. After a successful login, the user lands on 
the home page. 
* When on the home page for the first time, the user needs to set up his bank 
information (account number) and add a secret that can be used to transact with 
the bank.
* The user can view and buy the products from a corresponding page. 
* The user chooses products from these three products and decides to buy them.
* The amount required to buy them is calculated and a transaction request is sent to 
the bank with other bank information related to the user. 
* Once successful, a message is shown to the user.
* The e-commerce organization interacts with the bank to create a transaction record 
that will allow the supplier to collect the required money for the order from the e-commerce organization’s account. 
* A request to supply the ordered products is submitted to the supplier with the 
transaction record.
* The supplier validates this transaction record with the bank and once validated, the 
transaction amount is transferred to its account. 
* In the final step, this information is passed to the e-commerce organization and the 
organization updates its record so that the user can see that the chosen products have 
been supplied. 
* There is a mechanism for these entities – a user, the e-commerce organization, and the supplier- to get their bank balance.

These three organizations will expose their corresponding web APIs. All interactions among 
these organizations need to be carried out using these APIs. 

----
# About Next.js (From default official documentation)

This is a [Next.js](https://nextjs.org/) project bootstrapped with [`create-next-app`](https://github.com/vercel/next.js/tree/canary/packages/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `pages/index.js`. The page auto-updates as you edit the file.

[API routes](https://nextjs.org/docs/api-routes/introduction) can be accessed on [http://localhost:3000/api/hello](http://localhost:3000/api/hello). This endpoint can be edited in `pages/api/hello.js`.

The `pages/api` directory is mapped to `/api/*`. Files in this directory are treated as [API routes](https://nextjs.org/docs/api-routes/introduction) instead of React pages.

This project uses [`next/font`](https://nextjs.org/docs/basic-features/font-optimization) to automatically optimize and load Inter, a custom Google Font.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js/) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/deployment) for more details.
