# DigitReach

আলাদা digital service site — SMM (follower/like/view) + GGSoma Premium ডিজিটাল সার্ভিস।
আলাদা digital service brand।

- Hosting: GitHub Pages (এই repo, main branch root)
- Server: আগের Cloudflare Worker `tamaddun-design-server` reuse —
  এই site `X-TD-Site: digital` header পাঠায়, তাই GGSoma শুধু এখানেই চালু,
  design shop-এ বন্ধই থাকে।
- Admin: site-এর `#/admin` — SMM ও ডিজিটাল product-এর দাম বদলানো,
  আসল খরচ/বিক্রির দাম/লাভ, হিসাবের খাতা (ledger)। Customer শুধু বিক্রির দাম দেখে।
- SMM order আপাতত WhatsApp-এ manual (provider account খোলা হয়নি)।
- পরে নিজস্ব domain নিলে GitHub Pages custom domain বসানো যাবে।
