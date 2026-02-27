Type: Class
Name: Rule34vaultTagExtractor
Location: gallery_dl/extractor/rule34vault.py
Description: Extractor for tag/search pages on rule34vault.com. Matches URLs of the form `https://rule34vault.com/<tag>` (single path segment, no query string or fragment). Returns paginated media results with URLs from the `r34xyz.b-cdn.net` CDN.
Signature: __init__(self, match) -> None

Type: Class
Name: Rule34vaultPostExtractor
Location: gallery_dl/extractor/rule34vault.py
Description: Extractor for individual post pages on rule34vault.com. Matches URLs of the form `https://rule34vault.com/post/<numeric_id>`. Returns the single image or video URL for the post from the `r34xyz.b-cdn.net` CDN.
Signature: __init__(self, match) -> None

Type: Class
Name: Rule34vaultPlaylistExtractor
Location: gallery_dl/extractor/rule34vault.py
Description: Extractor for playlist pages on rule34vault.com. Matches URLs of the form `https://rule34vault.com/playlists/view/<numeric_id>`. Returns all media items in the playlist with URLs from the `r34xyz.b-cdn.net` CDN.
Signature: __init__(self, match) -> None
