# Evidence for chapel-lang/chapel-blog#97

Build: `CHPL_HOME=<stub with doc/util/literate_chapel.py> ./scripts/chpl_blog.py build -f` (Hugo 0.169.0), symlinks under `content/posts/announcing-chapel-2.1{0,1}/code/` removed in both runs.

## Before (upstream/main scripts, symlinks removed)

First `console` block of each article renders as an empty `<code>` element (no error from Hugo):

```
== 2.10
data-lang="console"></code></pre></div>
== 2.11
data-lang="console"></code></pre></div>
```

## After (this PR, symlinks removed)

`content-gen/posts/announcing-chapel-2.1{0,1}/code/` now contains `announcing-chapel-2.1{0,1}.good`, and the blocks render:

### announcing-chapel-2.10: first `{{< console fname="announcing-chapel-2.10.good" >}}` block (rendered text)

```
((), (w = 78), (x = 45), (y = 33.3), (z = hi))
((y = 33.3333), (z = hello))
((), (w = 156), (x = 90), (y = 66.6), (z = hihi))
```

### announcing-chapel-2.11: first `{{< console fname="announcing-chapel-2.11.good" >}}` block (rendered text)

```
Hello from base class!
Hello from derived class!
Hello from base class!
Hello from derived class!
Hello from base class!
Hello from derived class!
Hello from base class!
Hello from derived class!
```
