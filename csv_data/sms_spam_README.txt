SMS spam messages (sms_spam.csv)
================================

Used in: DSC 210 Homework 8 (Module 12, text as data). Revised 2026-11-28 with a stricter keyword list.

Source
------
SMS Spam Collection v.1: 5,572 English text messages, each labeled "ham" (ordinary) or "spam".
T. A. Almeida, J. M. Gomez Hidalgo, and A. Yamakami (2011), "Contributions to the Study of
SMS Spam Filtering: New Collection and Results," Proceedings of the 11th ACM Symposium on
Document Engineering (DocEng '11).
Distributed through the UCI Machine Learning Repository: https://archive.ics.uci.edu/dataset/228/sms+spam+collection
Copy used to build this file: https://github.com/justmarkham/pycon-2016-tutorial (data/sms.tsv), downloaded 2026-11-28.

Changes made for DSC 210
------------------------
1. 358 messages (254 ham, 104 spam) were removed because they contain profanity, sexual content,
   or drug references, matched with a keyword list kept by the instructor.
2. 229 more messages (all ham) were removed because they contain placeholder markers (&lt;#&gt;,
   &lt;DECIMAL&gt;, &lt;TIME&gt;, &lt;URL&gt;, &lt;EMAIL&gt;). They appear to stand in for removed
   numbers, times, and links; the source documentation does not say. These markers appear only in ham, so a model could
   learn them as a shortcut.
3. The HTML code &amp; was converted back to & (70 ham messages).

4,985 messages remain (4,342 ham, 643 spam; 12.9% spam). Otherwise the message text and the
duplicates are as in the source.

Columns
-------
label    "ham" or "spam"
message  the text of the message, as typed

Notes
-----
- 371 messages are exact copies of an earlier message (285 ham, 86 spam).
- Keyword filtering is imperfect; a few remaining spam messages advertise dating or chat services in mild terms.
