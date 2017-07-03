As described in [InnovationStory](InnovationStory), we had problems to share a page of lost item to Facebook. The image on the page were hosted using the feature on Google Cloud Storage that enables administrator to host a file using Google's huge infrastructure.

The original idea was to use [getMediaLink](https://developers.google.com/resources/api-libraries/documentation/storage/v1/java/latest/com/google/api/services/storage/model/StorageObject.html#getMediaLink()) method of Storage object on the cloud bucket. The implementation was successful as such, but wasn't interoperable with Facebook. Facebook considered the URL Google uses to host files as harmful. Facebook denied to share the page at all.

One possible solution would have been to relay images through the server itself. This felt a little bit of awkward since the file would have first had to been downloaded to the server and only after then it would have been able to be served to the client. Much more elegant would be to serve the file directly from Google's own infrastructre as the file is placed there in the first place.

## Google Cloud storage bucket

We chose the Google Cloud Storage so we would not be reliant on the local storage for the images. It occured to me that Google enables one to [host files](https://cloud.google.com/storage/docs/hosting-static-website) directly from the bucket itself.

Hosting files statically from the bucket has a significant drawback. Only http is supported. Google does serve files also from a https-endpoint, but you can't use custom URL for your own domain name. Well, you can use your custom endpoint, but the certificate doesn't mach the URL, as Google's default URL for the storage endpoint is used in the cn of the certificate. This will cause an error on the browser. Of cource, as a simple solution one could use Google's own https endpoint, but again might we be in problems with Facebook not allowing the link.

## Google Cloud Load Balancer

[Load Balancer](https://cloud.google.com/load-balancing/) to the rescue. One is able to mount a SSL offloading load balancer in front of the Storage Bucket. The load balancer proxies the content from the bucket to a HTTPS endpoint. You'll get an ephemeral (or static) IP-address you can point your name service to with a DNS A-record. You only need a certificate to host the https endpoint.

## Certificates cost money

Traditionally certificates were expensive. We had plenty of choices between certificate authorities which claimed to build trust. However the trust was based on exchange of money from the client to the certificate authority. Frustrated to the fact that trust and privacy was something that could only be bought, the [Letsencrypt](https://letsencrypt.org) service was created.

Letsencrypt makes it easy to request trusted TLS certificates. The project has a certbot that automates the validation of the requestor. Validation is based on challenge-response workflows. In a basic workflow the challenge is handed for the certbot while requesting the certificate and the response is returned via the http service the certificate is requested for.

When the hosting service is in the cloud, we don't have the actual http server on our hands, which could be used to return the response while requesting the certificate. However, the certbot has also a [manual workflow](https://certbot.eff.org/docs/using.html#manual) for validating the certificate request and the ownership of the domain the certificate is requested for.

As long as you have an account on the Letsencrypt infrastructure and a server you can run the certbot on, you can initiate a request for a certificate free of charge. Letsencrypt certificates are valid only for three months, so you either will have to manually renew the certificate or build some kind of robot to do it for you. Maybe we will get back to this issue some time.

## Complete package

With Letsencrypt certificate, Google Load Balancer in front of the Google Cloud Storage bucket and the bucket itself hosting the image files, we have a complete workaround for Facebook not accepting Google Cloud endpoints for image hosting.

As long as we have applied Facebook's [Open Graph Markup](https://developers.facebook.com/docs/sharing/webmasters#markup) on our pages, Facebook now behaves friendly and renders nice preview of the page for users in social media.

## Costly load balancer

After running the package for few weeks it becomes apparent that GCP Load Balancer is not cheap. An hour for first 5 forwarding rules costs 25 cents. This makes 18 $ for a complete month in total. Still it is a reasonable cost for a service that you will need to run your endpoints fault tolerant. But for a demonstration project that should run near zero costs, it is a bit high.

As noted before, GCP Storage Bucket does have HTTPS endpoint. The objects in the bucket can be served using fixed URL: `https://storage.googleapis.com/{bucket-name}`. As it turns out, Facebook seems to consider this URL more friendly and doesn't block it. So by using bucket´s own sharing feature and fixed URL, you get very affordable option to share static images. As a side effect, you don't have to maintain the certificate for the endpoint separately.