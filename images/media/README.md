# Adding photos and videos

Drop new files in this folder (photos and posters) or in `videos/` (MP4), then copy one of the blocks below into `index.html`.

## Photo

Put the JPEG in `images/media/`, then add this inside `.media-photo-grid`:

```html
<figure class="media-photo">
    <img src="images/media/your-photo.jpg" alt="Describe who is in the photo and where it was taken" width="1200" height="1500" loading="lazy">
    <figcaption>Short caption.</figcaption>
</figure>
```

Use `media-photo-wide` on the figure if the photo should span the full row.

## Video

Put the MP4 in `videos/` and a poster JPEG in `images/media/`, then add this inside `.media-video-grid`:

```html
<figure class="media-video">
    <video class="media-player" controls playsinline preload="metadata" poster="images/media/your-poster.jpg">
        <source src="videos/your-video.mp4" type="video/mp4">
    </video>
    <figcaption>Short caption.</figcaption>
</figure>
```

Keep `preload="metadata"` and leave autoplay off. Write alt text for every image.
