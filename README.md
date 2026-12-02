# מעבדת הלילה

אתר Jekyll בעברית עם שני שיעורים דמיוניים וערכת העיצוב Minimal Mistakes. דף הבית נמצא ב-`index.md`, השיעורים בתיקייה `lessons/` והתפריט בקובץ `_data/navigation.yml`. בקישורים פנימיים בתוכן השתמשו במסנן `relative_url` כדי לשמור על נתיב הבסיס של האתר.

## תצוגה מקומית

נדרשים Ruby 3.2, Bundler, וכלי הבנייה של Ruby להתקנת הרחבות מקומיות. מתוך תיקיית הפרויקט הריצו:

```sh
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve
```

פתחו [את התצוגה המקומית](http://localhost:4000/JekyllDemo/). אם ב-Ubuntu הפקודה מותקנת בשם `bundle3.2`, השתמשו בשם הזה במקום `bundle`.

GitHub Actions בונה ומפרסם את האתר בכל דחיפה לענף `main`. בעדכון תלויות יש לשמור גם את השינויים ב-`Gemfile.lock`.
