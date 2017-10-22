`xkcd` is available as `xxkcd.xkcd`:

```python
from xxkcd import xkcd
# or
import xxkcd
xxkcd.xkcd
```

##### <code><sub><sup>xxkcd.</sup></sub>**xkcd**(_comic=None, keep_alive=False_)</code>:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Return a `xkcd` object that acts as a wrapper around the xkcd API. If `keep_alive` is true, caches for responses from the xkcd API will not be deleted until `xkcd.delete()` is called on that instance.

<code>xkcd.**json**</code>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Return a dictionary of the JSON returned from the API with errors corrected.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The format of the dictionary is as follows:

```
{
    'month': (the number of the month it was published. Possibly None.),
    'num': (int of the number of the comic),
    'link': (str of where the comic links to when clicked on, most commonly a larger version),
    'year': (the year it was published. Possibly None.),
    'news': (str of news that would be placed on the news ticker on the comic. Usually empty.),
    'safe_title': (str of url safe title),
    'transcript': (str of the transript. Possibly empty, usually for later comics),
    'alt': (str of the text that appears in the title attribute of the comic. Possibly empty.),
    'img': (str of the direct link to the image. Possibly empty, usually for interactive comics),
    'title': (str of the original title of the comic.),
    'day': (the number of the day it was published. Possibly None.)
}
```

<code>xkcd.**read_image**()</code>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Read from `xkcd.img` and return the binary data.

<code>xkcd.**stream_image**(_file=None, chunk_size=2048_)</code>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If `file` is `None`, yield the contents of the image as chunks of size `chunk_size`. Otherwise, write the chunks to `file` with `file.write(chunk)`. The last chunk will probably be smaller.

<code>xkcd.**date**()</code>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Construct a [`datetime.date`](https://docs.python.org/3/library/datetime.html#available-types) from `self.day`, `self.month` and `self.year`.

<code>xkcd.**delete**()</code>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Deletes all the cache so that the xkcd API will be queried again.

<code>xkcd.**back**()</code>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Returns the previous comic. For example, `xkcd(3).back() == xkcd(2)`. Raises `StopIteration` for `xkcd(1)`.

<code>xkcd.**next**()</code>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Returns the next comic. For example, `xkcd(5).next() == xkcd(6)`. Raises `StopIteration` for the latest comic.

<code>xkcd.**some_key**</code>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(For `month`, `num`, `link`, `year`, `news`, `safe_title`, `transcript`, `alt`, `img`, `title`, `day`) return `self.json['some_key']`. E.g.: `xkcd(5).num == 5`, `xkcd(10).year == 2006`

<code>xkcd.**explain_xkcd**</code>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The link to the third-party [explain xkcd](http://explainxkcd.com/) explanation for the comic.

<code>xkcd.**url**</code>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The link to the comic at the [xkcd website](https://xkcd.com) for this comic.

<code>xkcd.**mobile_url**</code>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The link to the comic at the [mobile xkcd website](https://m.xkcd.com) for this comic.

<code>xkcd.**image_filename**</code>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Suggested name for the image file. Taken from the url of the image file. `None` if there is no image.

<code>xkcd.**image_name**</code>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The extensionless name of the image file.

<code>xkcd.**image_ext**</code>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The file extension for the image.

<code>xkcd.**image_mime**</code>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The mime type of the file discerned from the extension. `'application/octet-stream'` if unknown, `None` if there is no image. Currently, there are no comics that will give the mime type of `'application/octet-stream'`.

_classmethod_ <code>xkcd.**latest**()</code>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Return the number of the latest comic.

> Note: This is still affected by the cache. To purge the cache for the latest comic, run `xkcd().delete()`.

_classmethod_ <code>xkcd.**random**()</code>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Return a `xkcd` object for a random comic.

_classmethod_ <code>xkcd.**range**(_from\__=1, _to_=None, _step_=1)</code>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Return a range object. `to` defaults to the latest comic, making it a range over all the comics.

_classmethod_ <code>xkcd.**antigravity**()</code>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;???
