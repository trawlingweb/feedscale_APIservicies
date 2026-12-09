# Using Basic Boolean Queries in the TrawlingWeb LinkedIn API

TrawlingWeb APIs accept boolean queries combined with Lucene syntax expressions. Below are practical examples to help you optimize your searches with the LinkedIn API.

These expressions can only be used inside the `q=` parameter of the API call.

## Always inside `q=`
Boolean queries or Lucene syntax must always go inside the `q=` parameter. Everything inside `q=` is the additional query attached to the API call. The effective result is: *(Worker keywords) AND (your `q`)*.

## Essential Boolean operators AND, OR and NOT

| Operator    | Use                                                                                       | Example                  |
| :---------: | :---------------------------------------------------------------------------------------- | :----------------------: |
| x **AND** y | Both "**x**" and "**y**" will appear in the retrieved documents.                          | "banking" AND "mortgages"|
| x **OR** y  | Retrieved documents contain "**x**", "**y**" or both. Parentheses are recommended.        | ("banking" OR "insurance")|
|  **NOT** x  | Documents that include "**x**" are not retrieved.                                         | NOT "mortgages"          |

### Parentheses

Use parentheses to wrap OR statements. For example: _(banking OR insurance OR investment)_

### Quotes

Use quotes to search for exact phrases of more than one word. For example: _"digital transformation"_

> Quotes are used inside `q=`. In contrast, a Worker's keywords (`words` in `/create`) **do not accept quotes** or special characters: see [04_Workers_Creation](04_Workers_Creation.md).

# Using Lucene Query Syntax

1.  **Term query**: `unicef`

2.  **Phrase query**: `"digital transformation"`

3.  **Wildcard query**: `?` replaces one character, `*` replaces zero or more.

    ```
    - bank?   : (would return banks or banky...)
    - cyber*  : (cybersecurity, cybernetics...)
    ```

4.  **Boolean operators**: `AND`, `OR`, `NOT`.

    ```
    banking AND "digital transformation"
    banking OR insurance
    banking AND NOT mortgages
    ```

5. **Field-specific queries**: On LinkedIn the searchable fields are `text` (post text), `user_name` (profile or page slug) and `user_screen_name` (display name).
   ```
   text:"artificial intelligence"
   user_name:itau-uruguay
   user_screen_name:"Itaú Uruguay"
   ```

   ***Remember: boolean or Lucene queries always go inside `q=`.***

### Useful grouping example

```
(banking OR insurance) AND (innovation NOT crisis)
```

### Most used query examples

* Posts from a specific page mentioning "sustainability":

  ```
  user_name:itau-uruguay AND text:sustainability
  ```

* Posts mentioning "jobs" but not "layoffs":
  ```
  jobs NOT layoffs
  ```

* Global search (no WORKERID) limited to the universe of your Workers:
  ```
  https://linkedin.trawlingweb.com/posts/?token={APIKEY}&q=sustainability
  ```

### Reserved characters

> Lucene reserved characters are: + - = & | > < ! () {} [] ^ " ~ * ? : \ /
> To search for them literally, escape them with `\` (for example `url:https\:\/\/www.linkedin.com`).

### More information

See the Lucene syntax manual ([here](https://lucene.apache.org/core/2_9_4/queryparsersyntax.html)), the basis of our search engine.

---

# Contact
If you have any questions, need assistance, or wish to purchase or extend your services, please contact us.

**SAT (Technical Support):**
* [SAT email](mailto:support@trawlingweb.com)
* [Official documentation](https://github.com/trawlingweb/APIservicies/tree/main/API%20linkedin)

**SAC (Administrative Support):**
* [SAC email](mailto:gestion@trawlingweb.com)

**Sales:**
* [Sales email](mailto:sales@trawlingweb.com)
