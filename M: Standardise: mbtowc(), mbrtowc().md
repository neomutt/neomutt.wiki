# Standardise: mbtowc(), mbrtowc()

## Description

two similar functions, pick one:

- 1\*`mbtowc()`
- 21\*`mbrtowc()`

**mbtowc()**
```c
mutt/mbyte.c:146:    if (mbtowc(&wc, p, MB_CUR_MAX) >= 0)
```

**mbrtowc()**
```c
alias.c:257:  for (; s && *s && (dry || destlen) && (l = mbrtowc(&wc, s, MB_CUR_MAX, &mb)) != 0;
curs_lib.c:748:  for (; n && (k = mbrtowc(&wc, s, n, &mbstate1)); s += k, n -= k)
curs_lib.c:914:  for (; len && (k = mbrtowc(&wc, s, len, &mbstate)); s += k, len -= k)
curs_lib.c:962:  for (w = 0; n && (cl = mbrtowc(&wc, src, n, &mbstate)); src += cl, n -= cl)
curs_lib.c:1012:  for (w = 0; n && (k = mbrtowc(&wc, s, n, &mbstate)); s += k, n -= k)
enter.c:712:        k = mbrtowc(&wc, &c, 1, &mbstate);
help.c:115:  for (; len && (k = mbrtowc(&wc, *macro, len, &mbstate1)); *macro += k, len -= k)
help.c:178:  for (m = wid, n = 0; len && (k = mbrtowc(&wc, s, len, &mbstate)) && (n <= wid);
init.c:314:  while (slen && (k = mbrtowc(NULL, s, slen, &mbstate)))
init.c:318:      mutt_debug(1, "mbrtowc returned %d converting %s in %s\n",
menu.c:269:    else if ((k = mbrtowc(&wc, (char *) s, n, &mbstate)) > 0)
mutt/mbyte.c:65:  k = mbrtowc(&wc, s, n, &mbstate);
mutt/mbyte.c:296:    for (; (k = mbrtowc(&wc, buf, MB_LEN_MAX, &st)) && k != (size_t)(-1) &&
mutt/mbyte.c:353:  for (; (l = mbrtowc(&w, s, MB_CUR_MAX, &mb)) != 0; s += l)
mutt/mbyte.c:421:  for (; (k = mbrtowc(&wc, p, MB_LEN_MAX, &mbstate1)); p += k)
pager.c:1129:    k = mbrtowc(NULL, (char *) buf, len, &mbstate);
pager.c:1245:    k = mbrtowc(&wc, (char *) buf + ch, cnt - ch, &mbstate);
pager.c:1250:      mutt_debug(1, "mbrtowc returned %lu; errno = %d.\n", k, errno);
pager.c:1283:      size_t k1 = mbrtowc(&wc1, (char *) buf + ch + k, cnt - ch - k, &mbstate1);
pager.c:1287:            mbrtowc(&wc1, (char *) buf + ch + k + k1, cnt - ch - k - k1, &mbstate1);
pager.c:1309:        k1 = mbrtowc(&wc1, (char *) buf + ch + k, cnt - ch - k, &mbstate1);
```

