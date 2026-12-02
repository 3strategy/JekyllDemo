---
layout: single
title: ספירת אותות
permalink: /lessons/count-signals/
classes: wide
---

צוות הלילה שמר את ספירת ההבזקים משלוש המשואות. נכניס את הערכים לרשימה ונחשב את הסכום.

שמרו את הקוד בקובץ <bdi dir="ltr"><code>count_signals.py</code></bdi> והריצו בטרמינל את הפקודה <bdi dir="ltr"><code>python3 count_signals.py</code></bdi>.

```python
signals = [3, 5, 2]
total = sum(signals)
print(f"Total signals: {total}")
```

התוכנית תדפיס <bdi dir="ltr"><code>Total signals: 10</code></bdi>. הוסיפו תצפית של ארבעה הבזקים לרשימה ובדקו איך הסכום משתנה.

לתיעוד של הפונקציה אפשר לעיין בכתובת <bdi dir="ltr"><a href="https://docs.python.org/3/library/functions.html#sum">https://docs.python.org/3/library/functions.html#sum</a></bdi>.

[חזרה ליומן התצפיות]({{ '/lessons/observation-log/' | relative_url }})
