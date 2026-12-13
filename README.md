# Invoice Matching

> **中文摘要**：統一發票自動對獎小工具。程式會從財政部電子發票整合服務平台抓取最新一期的中獎號碼，使用者輸入發票號碼後，自動比對特別獎、特獎，以及頭獎到六獎。末幾碼的比對以遞迴實作：從 8 碼開始比，不中就少比一碼，直到末 3 碼。

A small command-line tool for checking Taiwan's uniform-invoice lottery. It scrapes the latest winning numbers from the Ministry of Finance website and checks the invoice numbers you type in.

## Features

- Fetches the current winning numbers from the [Ministry of Finance e-invoice platform](https://invoice.etax.nat.gov.tw/index.html) with `requests` and `BeautifulSoup`.
- Checks the special prize (NT$10 million) and grand prize (NT$2 million) by exact match.
- Checks the first to sixth prizes against each of the three first-prize numbers, using a **recursive suffix match**.
- Lets you check as many invoices as you like in one session.

## How the matching works

Lower prizes depend on how many trailing digits match one of the first-prize numbers:

| Matching trailing digits | Prize |
| --- | --- |
| 8 | First prize, NT$200,000 |
| 7 | Second prize, NT$40,000 |
| 6 | Third prize, NT$10,000 |
| 5 | Fourth prize, NT$4,000 |
| 4 | Fifth prize, NT$1,000 |
| 3 | Sixth prize, NT$200 |

`match_digits(number, jp, digits)` compares the last `digits` digits. If they differ, it calls itself with `digits - 1`; below 3 digits it stops with no prize. The recursion is at most 6 levels deep.

## Example

```text
請輸入你的發票號碼：12345678
頭獎號碼為:99999678，與此組號碼比對:對中3位號碼，恭喜獲得六獎 2 百元！
頭獎號碼為:12345678，與此組號碼比對:對中8位號碼，恭喜獲得頭獎 20 萬元！
頭獎號碼為:00000000，與此組號碼比對:銘謝惠顧!
```

*(Winning numbers in this example are made up.)*

## Run

```bash
pip install -r requirements.txt
python invoice_matching.py
```

## Notes

The scraper reads the winning numbers by the HTML classes the website uses today. If the website changes its layout, `parse_jackpot_numbers` will need updating.
