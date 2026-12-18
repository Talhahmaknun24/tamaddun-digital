# তামাদ্দুন ডিজিটাল (Tamaddun Digital)

আলাদা digital service site — SMM (follower/like/view) + GGSoma Premium ডিজিটাল সার্ভিস।
Design shop (tamaddun.cv) থেকে আলাদা।

- Hosting: GitHub Pages (এই repo, main branch root)
- Server: আগের Cloudflare Worker `tamaddun-design-server` reuse —
  এই site `X-TD-Site: digital` header পাঠায়, তাই GGSoma শুধু এখানেই চালু,
  design shop-এ বন্ধই থাকে।
- Admin: site-এর `#/admin` — SMM ও ডিজিটাল product-এর দাম বদলানো,
  আসল খরচ/বিক্রির দাম/লাভ, হিসাবের খাতা (ledger)। Customer শুধু বিক্রির দাম দেখে।
- SMM order আপাতত WhatsApp-এ manual (provider account খোলা হয়নি)।
- পরে domain: `digital.tamaddun.cv` — ola.cv DNS-এ CNAME `digital` →
  `talhahmaknun24.github.io` বসিয়ে GitHub Pages custom domain দিলেই হবে।
  Worker CORS-এ origin আগেই যোগ করা আছে।
