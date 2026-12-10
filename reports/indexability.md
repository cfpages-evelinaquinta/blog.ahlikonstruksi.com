# Indexability Audit

- Site: `https://blog.ahlikonstruksi.com`
- Date: 2026-12-10
- Near-duplicate cutoff: 0.75
- Scope: tracked `.html` files (repo is source of truth)

## Summary

| Metric | Count |
|---|---:|
| Pages | 49 |
| WORTHY | 2 |
| FIX-FIRST | 13 |
| NOT-INDEXABLE | 34 |
| Hard failures | 34 |

## Per-page

| URL | Score | Verdict | Failing checks |
|---|---:|---|---|
| `/` | 82 | WORTHY | sitemap, title, meta_description, structured_data |
| `/about/` | 78 | FIX-FIRST | sitemap, word_count, title, meta_description, structured_data |
| `/at-vero-eos-et-accusamus-et-iusto-odio-dignissimos-ducimus-qui-blanditiis` | 57 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, meta_description, structured_data |
| `/author/syamsul/` | 66 | NOT-INDEXABLE | canonical, sitemap, click_depth, title, meta_description, structured_data |
| `/blog/` | 73 | NOT-INDEXABLE | canonical, sitemap, title, meta_description, structured_data |
| `/category/business/` | 73 | NOT-INDEXABLE | canonical, sitemap, title, meta_description, structured_data |
| `/category/uncategorized/` | 68 | NOT-INDEXABLE | canonical, sitemap, word_count, title, meta_description, structured_data |
| `/contact/` | 78 | FIX-FIRST | sitemap, word_count, title, meta_description, structured_data |
| `/course/` | 82 | WORTHY | sitemap, title, meta_description, structured_data |
| `/courses/` | 78 | FIX-FIRST | sitemap, word_count, title, meta_description, structured_data |
| `/et-harum-quidem-rerum-facilis-est-et-expedita-distinctio` | 57 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, meta_description, structured_data |
| `/hello-world` | 52 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, word_count, title, meta_description, structured_data |
| `/index.php/2020/10/23/at-vero-eos-et-accusamus-et-iusto-odio-dignissimos-ducimus-qui-blanditiis/` | 76 | FIX-FIRST | sitemap, click_depth, title, meta_description, structured_data |
| `/index.php/2020/10/23/et-harum-quidem-rerum-facilis-est-et-expedita-distinctio/` | 76 | FIX-FIRST | sitemap, click_depth, title, meta_description, structured_data |
| `/index.php/2020/10/23/nemo-enim-ipsam-voluptatem-quia-voluptas-sit-aspernatur-aut/` | 76 | FIX-FIRST | sitemap, click_depth, title, meta_description, structured_data |
| `/index.php/2020/10/23/quis-autem-vel-eum-iure-reprehenderit-qui-in-ea-voluptate/` | 76 | FIX-FIRST | sitemap, click_depth, title, meta_description, structured_data |
| `/index.php/2020/10/23/sed-ut-perspiciatis-unde-omnis-iste-natus-error-sit-voluptatem/` | 76 | FIX-FIRST | sitemap, click_depth, title, meta_description, structured_data |
| `/index.php/2022/11/03/hello-world/` | 71 | FIX-FIRST | sitemap, click_depth, word_count, title, meta_description, structured_data |
| `/index.php/about/` | 71 | FIX-FIRST | sitemap, click_depth, word_count, title, meta_description, structured_data |
| `/index.php/author/syamsul/` | 66 | NOT-INDEXABLE | canonical, sitemap, click_depth, title, meta_description, structured_data |
| `/index.php/blog/` | 66 | NOT-INDEXABLE | canonical, sitemap, click_depth, title, meta_description, structured_data |
| `/index.php/category/business/` | 66 | NOT-INDEXABLE | canonical, sitemap, click_depth, title, meta_description, structured_data |
| `/index.php/category/uncategorized/` | 62 | NOT-INDEXABLE | canonical, sitemap, click_depth, word_count, title, meta_description, structured_data |
| `/index.php/contact/` | 71 | FIX-FIRST | sitemap, click_depth, word_count, title, meta_description, structured_data |
| `/index.php/course/` | 76 | FIX-FIRST | sitemap, click_depth, title, meta_description, structured_data |
| `/index.php/courses/` | 71 | FIX-FIRST | sitemap, click_depth, word_count, title, meta_description, structured_data |
| `/index.php/tag/business/` | 66 | NOT-INDEXABLE | canonical, sitemap, click_depth, title, meta_description, structured_data |
| `/index.php/tag/success/` | 66 | NOT-INDEXABLE | canonical, sitemap, click_depth, title, meta_description, structured_data |
| `/index.php/wp-json/` | 57 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, meta_description, structured_data |
| `/index.php/wp-json/wp/v2/categories/1/` | 52 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, word_count, title, meta_description, structured_data |
| `/index.php/wp-json/wp/v2/categories/2/` | 52 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, word_count, title, meta_description, structured_data |
| `/index.php/wp-json/wp/v2/pages/11/` | 52 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, word_count, title, meta_description, structured_data |
| `/index.php/wp-json/wp/v2/pages/13/` | 52 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, word_count, title, meta_description, structured_data |
| `/index.php/wp-json/wp/v2/pages/14/` | 52 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, word_count, title, meta_description, structured_data |
| `/index.php/wp-json/wp/v2/pages/35/` | 52 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, word_count, title, meta_description, structured_data |
| `/index.php/wp-json/wp/v2/posts/1/` | 57 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, meta_description, structured_data |
| `/index.php/wp-json/wp/v2/posts/204/` | 57 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, meta_description, structured_data |
| `/index.php/wp-json/wp/v2/posts/205/` | 57 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, meta_description, structured_data |
| `/index.php/wp-json/wp/v2/posts/206/` | 57 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, meta_description, structured_data |
| `/index.php/wp-json/wp/v2/posts/207/` | 57 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, meta_description, structured_data |
| `/index.php/wp-json/wp/v2/posts/218/` | 57 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, meta_description, structured_data |
| `/index.php/wp-json/wp/v2/tags/3/` | 52 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, word_count, title, meta_description, structured_data |
| `/index.php/wp-json/wp/v2/tags/4/` | 52 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, word_count, title, meta_description, structured_data |
| `/index.php/wp-json/wp/v2/users/1/` | 52 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, word_count, title, meta_description, structured_data |
| `/nemo-enim-ipsam-voluptatem-quia-voluptas-sit-aspernatur-aut` | 57 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, meta_description, structured_data |
| `/quis-autem-vel-eum-iure-reprehenderit-qui-in-ea-voluptate` | 57 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, meta_description, structured_data |
| `/sed-ut-perspiciatis-unde-omnis-iste-natus-error-sit-voluptatem` | 57 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, title, meta_description, structured_data |
| `/tag/business/` | 66 | NOT-INDEXABLE | canonical, sitemap, click_depth, title, meta_description, structured_data |
| `/tag/success/` | 66 | NOT-INDEXABLE | canonical, sitemap, click_depth, title, meta_description, structured_data |
