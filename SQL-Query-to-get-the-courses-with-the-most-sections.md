```sql
SELECT subject, course_num, COUNT(*) as cnt 
FROM public.sections 
WHERE term_code = '202031'
GROUP BY (subject, course_num)
ORDER BY cnt DESC;
```

The answer is basically KINE 199 and CHEM 119, both with 181 sections for Fall 2020 (202031).