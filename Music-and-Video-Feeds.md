# Music News Feed

On the MSN TV 2 Music page, which is stored locally in the firmware, a feed is loaded on the upper left pane containing links to music news and music videos, likely pointing to MSN sites. This would be fetched by contacting the URL in the `home::backendproxy` service if it was added to the user's service list by the MSN TV servers. The original URL used for `home::backendproxy` is unknown. The MSN TV 2 would make a `GET` request to this service via AJAX with this query string: `?mid=MSNTV&ds=64&guid=&time=00:00&feature=radiohomepage`.

The `home::backendproxy` service would reply with an XML document. Thankfully, the firmware stores an XSL stylesheet that documents how the XML is structured, so we know what this XML document is. It contains a list of news items grouped by type, including the link and necessary metadata.

An example of the XML response looks like this:

```xml
<?xml version="1.0"?>
<items>
  <itemgroup type="feed">
    <item>
      <url>http://www.google.com</url>
      <title>News Entry 1</title>
    </item>
    <item>
      <url>http://www.google.com</url>
      <title>News Entry 2</title>
    </item>
    <item>
      <url>http://www.google.com</url>
      <title>News Entry 3</title>
    </item>
    ...
  </itemgroup>
  <itemgroup type="MSNVideo">
    <item videoGuid="925dd1c7-07fa-4a77-b895-cc6d5b9725fd">
      <image url="http://somecdn.com/image.jpg"/>
      <headline>MSNVideo headline</headline>
      <Topic>topic</Topic>
      <Category>category</Category>
    </item>
    <item videoGuid="ffffffff-ffff-ffff-ffff-ffffffffffff">
      <image url="http://somecdn.com/image.jpg"/>
      <headline>MSNVideo headline 2</headline>
      <Topic>topic</Topic>
      <Category>category</Category>
    </item>
    ...
  </itemgroup>
</items>
```

`itemgroup` stores specific kinds of `item` nodes, organizing them by what type of news feed they represent. The only feed types the MSN TV music page recognizes are `feed` (Music news) and `MSNVideo` (music videos), although there is the possibility that there might have been more undocumented `itemgroup`s sent by backendproxy.

`item`s in the feed `itemgroup` contain `url` and `title` nodes. It's as simple as it gets.

`item`s in the MSNVideo `itemgroup` contain a bit more information, however. These nodes have a `videoGuid` attribute containing a GUID for the music video on MSN Video. They also carry sub-nodes for an optional music video thumbnail (presumably from a CDN), the headline text, and IDs for the MSN Video topic and category the video belongs to. This information is then used by the Music page to create links to the MSN TV Video service for these videos, which will then appear to the end user. This is done by adding the item properties as query parameters to the URL in the `home::videoplus` service:
- Example URL: `http://msntv.msn.com/pages/MSNVideo/main.aspx?i={videoGuid}&p={Topic}_{Category}`

# Radio Station List

The Music home page will also make a `GET` request to an XML service on the `home::radioplus` service (original URL unknown, although it was possibly hosted on msntv.msn.com), using the query string `?page=musicHomeStations` in the request. It will do this to pull a list of featured MSN Radio stations and display them as links to the end user (although it will work with any audio streaming URLs of your choosing).

The service will respond with an XML document containing a list of featured stations for the page to display. While the original XML response is currently lost, most of the necessary node structure was able to be approximated based on the JavaScript of the Music page:

```xml
<?xml version="1.0"?>
<response>
  <metadata isPlusUser="false" />
  <FeaturedStations>
    <station plus="False" name="'70s Soul &amp; R&amp;B" description="Description 1" url="http://www.somesite.com/stream.asx" />
    <station plus="False" name="Americana" description="Description 2" url="http://www.somesite.com/stream2.asx" />
    <station plus="False" name="Classic Rock" description="Description 3" url="http://www.somesite.com/stream3.asx" />
    <station plus="True" name="Hip-Hop Essentials" description="A paid station" url="http://paid.somesite.com/paidstream.asx" />
  </FeaturedStations>
</response>
```

The XML will contain a list of up to 4 stations, including the station's name, the description (which appears at the bottom of the Music page), the stream URL to tune in to, and a boolean value marking if the station is a "Plus" (MSN Radio Plus subscription) station. The MSN TV Music page can display up to 3 or 4 radio stations at once, and any extra stations specified in the XML will simply not appear on the Music page.

The XML will also contain a `metadata` node with an `isPlusUser` attribute, which is a boolean value that tells the MSN TV 2 if the MSN TV user currently logged in is subscribed to MSN Radio Plus. It is currently unknown how `home::radioplus` is able to fetch this information (or if it is relevant) as the Music page JavaScript does not send authentication details by itself. If a station's `plus` attribute is `True` and `isPlusUser` is not also set to `true`, then the station's links will be set to an upsell page at the `home::radioplus` service's URL when rendered on the Music page (`[home::radioplus URL]?page=upsell`).

# Video home page

TODO