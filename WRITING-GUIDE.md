# P.Rj Nadim — Writing Library Guide

এই ওয়েবসাইটে বই, গল্প, কবিতা ও ভাবনা দেখাতে `writings.json` ফাইল ব্যবহার করা হয়।

## নতুন লেখা যোগ করার নিয়ম

1. GitHub-এ `mdnadimprj/mdnadimprj.github.io` repository খোলো।
2. `writings.json` ফাইল খোলো।
3. Edit (পেন্সিল) চাপো।
4. নিচের নমুনার মতো একটি entry `entries` array-এর মধ্যে যোগ করো।
5. Commit changes করো। কয়েক মিনিট পর ওয়েবসাইটে লেখা দেখা যাবে।

## নমুনা: একটি বই (দুই অধ্যায়)

```json
{
  "entries": [
    {
      "id": "my-first-book",
      "type": "book",
      "language": "both",
      "title_bn": "আমার প্রথম বই",
      "title_en": "My First Book",
      "description_bn": "বইটির সংক্ষিপ্ত পরিচিতি এখানে লিখবে।",
      "description_en": "Write a short description of your book here.",
      "cover": "",
      "chapters": [
        {
          "title_bn": "প্রথম অধ্যায়",
          "title_en": "Chapter One",
          "content_bn": "এখানে প্রথম অধ্যায়ের সম্পূর্ণ লেখা লিখবে।",
          "content_en": "Write the English version of chapter one here."
        },
        {
          "title_bn": "দ্বিতীয় অধ্যায়",
          "title_en": "Chapter Two",
          "content_bn": "এখানে দ্বিতীয় অধ্যায়ের লেখা লিখবে।",
          "content_en": "Write the English version of chapter two here."
        }
      ]
    }
  ]
}
```

## লেখার ধরন

- `book` — বই; `chapters` ব্যবহার করো।
- `story` — গল্প; `content_bn` এবং/অথবা `content_en` ব্যবহার করো।
- `poem` — কবিতা।
- `thought` — ভাবনা / ডায়েরি।

## গুরুত্বপূর্ণ

- JSON-এর কমা, quotation mark ও bracket ঠিক রাখতে হবে।
- `id` প্রতিটি লেখার জন্য আলাদা রাখবে; ইংরেজি অক্ষর, সংখ্যা ও hyphen ব্যবহার করো।
- বাংলা লেখা হলে `language` হবে `bn`; ইংরেজি হলে `en`; দুই ভাষা থাকলে `both`।
- `cover` ফাঁকা রাখলে সাইটে ডিফল্ট কভার দেখাবে। ছবি যোগ করতে চাইলে repository-তে আপলোড করে তার relative path দাও, যেমন `covers/book-one.jpg`।
- এই সাইটটি GitHub Pages-এর static website। এখানে কোনো login-protected admin panel বা server-side database নেই; প্রকাশ করতে GitHub repository-তে ফাইল আপডেট করতে হয়।
