## Inserting GIFs into documentation

If you wish to include images from the LED matrix in your article, you can use something like [[ezgif|http://ezgif.com/resize/]]:

* Find the direct URL to the GIF image. You can do this by browsing to the image in GitHub and clicking Raw:
 * [[For example, this heater GIF|https://github.com/ninjasphere/sphere-go-led-controller/blob/master/ninjapack/root/opt/ninjablocks/drivers/sphere-go-led-controller/images/heater-on.gif]]
 * Copy the Raw URL into ezgif and click "Upload"
 * Resize the image to the required size. Pick `Gifsicle` as the resize method, as this produces sharp edges on the image, leading to a clearer image
 * Save the image somewhere and upload to an image hosting site (e.g. imgur). The images hosted on ezgif may not remain on the server for long, so it's best to store them elsewhere
 * Use Markdown to insert the image:

`![Image description here](http://example.com/image.gif)`