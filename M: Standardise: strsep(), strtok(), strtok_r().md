# Standardise: strsep(), strtok(), strtok_r()

## Description

three similar functions, pick one:

- 3\*`strsep()`
- 28\*`strtok()`
- 3\*`strtok_r()`

**strtok()**
```c
edit.c:165:  while ((msg = strtok(msg, " ,")) != NULL)
handler.c:921:    while ((p = strtok(p, ",")) != NULL)
handler.c:1221:  lang = strtok(preferred_languages, ",");
handler.c:1252:    lang = strtok(NULL, ",");
mh.c:179:    t = strtok(buf, " \t:");
mh.c:192:    while ((t = strtok(NULL, " \t:")))
mutt/address.c:640:    while ((r = strtok(r, " \t")) != NULL)
mutt/date.c:473:  while ((t = strtok(t, " \t")) != NULL)
mutt/date.c:555:            t = strtok(NULL, " \t");
ncrypt/crypt_gpgme.c:4132:  for (char *t = strtok(scratch, " ,.:\"()<>\n"); t;
ncrypt/crypt_gpgme.c:4133:       t = strtok(NULL, " ,.:\"()<>\n"))
ncrypt/pgpkey.c:829:  for (char *t = strtok(scratch, " ,.:\"()<>\n"); t;
ncrypt/pgpkey.c:830:       t = strtok(NULL, " ,.:\"()<>\n"))
postpone.c:391:      t = strtok(np->data + 11, " \t\n");
postpone.c:395:        t = strtok(NULL, " \t\n");
query.c:139:    p = strtok(buf, "\t\n");
query.c:154:      p = strtok(NULL, "\t\n");
query.c:158:        p = strtok(NULL, "\t\n");
remailer.c:163:    t = strtok(line, " \t\n");
remailer.c:169:    t = strtok(NULL, " \t\n");
remailer.c:175:    t = strtok(NULL, " \t\n");
remailer.c:179:    t = strtok(NULL, " \t\n");
remailer.c:185:    t = strtok(NULL, " \t\n");
sendlib.c:1052:        while ((p = strtok(p, " \t\n")))
sendlib.c:2509:  while ((ps = strtok(ps, " ")))
sendlib.c:2545:      while ((ps = strtok(ps, " ")))
sendlib.c:2898:  char *tok = strtok(fcc_tok, ",");
sendlib.c:2908:  while ((tok = strtok(NULL, ",")) != NULL)
```

**strsep()**
```c
muttlib.c:1435:  while ((token = strsep(&xdg, ":")))
rfc3676.c:206:  for (words = 0; (p = strsep(&line, " "));)
tags.c:198:    while ((tag = strsep(&tags, " ")))
```

**strtok\_r()**
```c
init.c:2199:  for (char *p = strtok_r(s, ":", &q); p; p = strtok_r(NULL, ":", &q))
url.c:374:  tag = headers ? strtok_r(headers, "&", &p) : NULL;
url.c:376:  for (; tag; tag = strtok_r(NULL, "&", &p))
```

