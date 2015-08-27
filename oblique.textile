h2. Working Services

h3. Google App Engine

 * tmat http://api.kottnet.net/o-tmat.php
 * identica https://tumbolia-two.appspot.com/identica/${nick}/${args}
 * lastfm https://tumbolia-two.appspot.com/lastfm/${nick}/${args}
 * bruce https://tumbolia-two.appspot.com/fact/http://geekz.co.uk/schneierfacts/
 * eric https://tumbolia-two.appspot.com/fact/http://geekz.co.uk/esrfacts/
 * steps https://tumbolia-two.appspot.com/steps/${args}
 * soccer https://tumbolia-two.appspot.com/soccer/${args}
 * stupid https://tumbolia-two.appspot.com/stupid/${args}
 * unicode https://tumbolia-two.appspot.com/unicode/${args}
 * entity https://tumbolia-two.appspot.com/entity/${args}
 * internet https://tumbolia-two.appspot.com/internet/${args}
 * mirror https://tumbolia-two.appspot.com/mirror/
 * jira https://tumbolia-two.appspot.com/ticket/${sender}/${args}
 * vary https://tumbolia-two.appspot.com/vary/${args}
 * g https://tumbolia-two.appspot.com/search/${args}
 * answers https://tumbolia-two.appspot.com/search/site:answers.yahoo.com%20${args}
 * wik https://tumbolia-two.appspot.com/search/site:wikipedia.org%20${args}
 * sets https://tumbolia-two.appspot.com/sets/${args}
 * connect https://tumbolia-two.appspot.com/connect/${args}
 * isbn https://tumbolia-two.appspot.com/isbn/${args}
 * dwim https://tumbolia-two.appspot.com/dwim/${args}
 * whois https://tumbolia-two.appspot.com/wa/whois%20${args}
 * speak https://tumbolia-two.appspot.com/speak/${args}
 * trending https://tumbolia-two.appspot.com/py/%27%2C%20%27.join%28e%5Bu%27name%27%5D.encode%28%27utf-8%27%29%20for%20e%20in%20json.loads%28urllib.urlopen%28%27http%3A//api.twitter.com/1/trends/current.json%27%29.read%28%29%29%5Bu%27trends%27%5D.values%28%29%5B0%5D%29
 * ucode https://tumbolia-two.appspot.com/py/%5Ba%5B1%5D%20for%20a%20in%20%5Bline.split%28%27%3B%27%29%20for%20line%20in%20get%28%27http%3A//unicode.org/Public/UNIDATA/UnicodeData.txt%27%29.split%28%27%5Cn%27%29%5D%20if%20%27${args}%27%20in%20a%5B0%5D%5D
 * uname https://tumbolia-two.appspot.com/py/%5Ba%5B0%5D%20%2B%20%27%20%27%20%2B%20a%5B1%5D%20for%20%20a%20in%20%5Bline.split%28%27%3B%27%29%20for%20line%20in%20get%28%27http%3A//unicode.org/Public/UNIDATA/UnicodeData.txt%27%29.split%28%27%5Cn%27%29%20if%20line%5D%20if%20%27${args}%27%20in%20a%5B1%5D%5D
 * map https://tumbolia-two.appspot.com/map/${args}
 * bibl https://tumbolia-two.appspot.com/general/http://www.biblegateway.com/passage/%3fsearch=${args}||//x:p/x:span%5bstarts-with(@class,%27text%20%27)%5d/..
 * ud https://tumbolia-two.appspot.com/general/http://www.urbandictionary.com/define.php%3fterm=${args}||//x:div%5b@class=%27meaning%27%5d
 * jargon https://tumbolia-two.appspot.com/jargon/${args}
 * gaussfact https://tumbolia-two.appspot.com/general/http://www.gaussfacts.com/random||//x:div%5b@id=%27wrapper%27%5d/x:div%5b@class=%27post%27%5d%5b3%5d//x:a%5b@class=%27oldlink%27%5d
 * dety https://tumbolia-two.appspot.com/general/http://www.duden.de/rechtschreibung/${args}||//x:h2%5b%20contains(.,%20%22Herkunft%22)%5d/following::x:dl%5b1%5d
 * wikby https://tumbolia-two.appspot.com/py/wikby%20%3D%20load%28%22https%3A//raw.github.com/gist/3340491/wikby.py%3F02%22%29%3B%20wikby.wikby%28%22${args}%22%29
 * pick https://tumbolia-two.appspot.com/py/selector%20%3D%20load%28%22https%3A//raw.github.com/gist/3476758/selector.py%3F02%22%29%3B%20selector.selector%28%22${args}%22%29
 * wow https://tumbolia-two.appspot.com/py/realm%20%3D%20load%28%22https%3A//raw.github.com/gist/3499391/realm.py%22%29%3B%20realm.status%28%22${args}%22%29
 * books https://tumbolia-two.appspot.com/general/http%3A%2F%2Fwww.google.com%2Fbooks%3Fq%3D${args}||%2F%2Fx%3Afont%5Bcount(x%3Ab)%20%3D%205%5D%2Fx%3Ab%5B3%5D
 * campbell https://tumbolia-two.appspot.com/general/http://brucefacts.com/random.php%7C%7C//x:div%5b@id=%27pagebox%27%5d/x:div%5b@id=%27body%27%5d/x:div%5b@class=%27content%27%5d/x:div%5b@class=%27quoteBox%27%5d/x:div%5b@class=%27quoteBody%27%5d
 * norris https://tumbolia-two.appspot.com/general/http://4q.cc/index.php%3fpid=fact&person=chuck%7c%7c//x:div%5b@id=%27maincontent%27%5d/x:div%5b@id=%27content%27%5d/x:div%5b@id=%27factcontentbox%27%5d/x:div%5b@id=%27factcontenttext%27%5d/x:div%5b@id=%27factbox%27%5d

h3. Promoted

 * py http://inamidst.com/stuff/2011/deprecated/${nick}=Use%20.py
 * twit http://inamidst.com/stuff/2011/deprecated/${nick}=Use%20.twitter
 * twitter http://inamidst.com/stuff/2011/deprecated/${nick}=Use%20.twitter
 * wa http://inamidst.com/stuff/2011/deprecated/${nick}=Use%20.wa

h3. Swhack

 * moon http://inamidst.com/stuff/info/moonphase
 * uuid http://inamidst.com/stuff/info/uuid
 * rdns http://inamidst.com/services/rdns/${args}
 * glyph http://inamidst.com/stuff/info/glyph/${args}
 * query http://inamidst.com/services/query?args=${args}&nick=${nick}&sender=${sender}
 * web http://inamidst.com/misc/web?${args}
 * gender http://inamidst.com/stuff/2011/gender/${args}
 * flip http://www.jasondavies.com/phenny/flip?text=${args}
 * spark http://www.jasondavies.com/phenny/spark?ticker=${args}
 * wordofthems http://switchb.org/kpreid/2009/dict/random
 * wordmatch http://switchb.org/kpreid/2009/dict/match?db=enable&match=${args}&limit=20&sep=%20
 * rot13 http://www.waterpoint.org:8080/kpreid/rot13?t=${args}
 * suggest http://websitedev.de/temp-bin/suggest.pl?q=${args}
 * swhack http://swhack.com/search.cgi?${args}
 * text http://inamidst.com/stuff/2011/text/${args}
 * bitcoin http://dienw.com/swhack/bitcoin.py?${args}
 * youtube http://inamidst.com/stuff/2011/youtube/?uri=${args}
 * geo http://websitedev.de/temp-bin/geo.php?nick=${nick}&q=${args}
 * nokiageo http://crschmidt.net/mapping/location?q=${args}
 * ngrams http://websitedev.de/temp-bin/ngrams.php?nick=${nick}&q=${args}

h3. Other

 * crawl http://moo.netau.net/crawl.php?nick=${args}
 * tinyurl http://tinyurl.com/api-create.php?url=${args}
 * gcalc http://1337.xkqr.org/gcalc.php?exp=${args}&nick=${nick}
 * vecka http://1337.xkqr.org/vecka.php?nick=${nick}
 * hitta http://1337.xkqr.org/hitta.php?nick=${nick}&var=${args}
 * re http://1337.xkqr.org/regex.php?nick=${nick}&exp=${args}

h2. Broken Services

Broken services will be added here, and eventually removed!

Working services return one line in text/plain.

pre.
 * foursquare http://anymaps.appspot.com/fsvenueshort?id=${args}
 * sah http://scriptagainsthumanity.appspot.com/plaintext