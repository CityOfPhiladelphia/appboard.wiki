### [Back To Home](https://github.com/CityOfPhiladelphia/mapboard/wiki)

## Setup

To get started, you'll need to add the following tags to your HTML file.

> A full working example can be found in the `/example` folder in the code base. The following snippets are provided for convenience but may not be as up-to-date as the code.

### CSS

    <link rel="stylesheet" href="//code.jquery.com/ui/1.12.1/themes/ui-lightness/jquery-ui.css">
    <link rel="stylesheet" href="//unpkg.com/phila-standards@0.12.0/dist/css/phila-app.min.css">
    <link rel="stylesheet" href="//maxcdn.bootstrapcdn.com/font-awesome/4.5.0/css/font-awesome.min.css">


### JavaScript

> These are best added to the bottom of the HTML file, just before the closing `</body>` tag.

    <!-- JS -->
    <script src="//code.jquery.com/jquery-3.2.1.min.js"></script>
    <script src="//code.jquery.com/ui/1.12.1/jquery-ui.min.js"></script>

    <!-- JS: Mapboard dependencies -->
    <script src="//cdnjs.cloudflare.com/ajax/libs/lodash.js/4.17.10/lodash.core.min.js"></script>
    <script src="//cdnjs.cloudflare.com/ajax/libs/vue/2.3.3/vue.js"></script>
    <script src="//cdnjs.cloudflare.com/ajax/libs/vuex/3.0.1/vuex.js"></script>
    <script src="//code.jquery.com/ui/1.12.1/jquery-ui.min.js"></script>
    <script src="//unpkg.com/axios@0.16.2/dist/axios.min.js"></script>
    <script src="//cdnjs.cloudflare.com/ajax/libs/moment.js/2.18.1/moment.min.js"></script>

    <script src="//cdnjs.cloudflare.com/ajax/libs/leaflet/1.3.1/leaflet.js"></script>
    <script src="//unpkg.com/esri-leaflet@2.1.3"></script>

    <script src="//cdnjs.cloudflare.com/ajax/libs/react/15.6.1/react.min.js"></script>
    <script src="//cdnjs.cloudflare.com/ajax/libs/react/15.6.1/react-dom.min.js"></script>
    <script src="//cdnjs.cloudflare.com/ajax/libs/ol3/4.1.0/ol.js"></script>
    <script src="//s3.amazonaws.com/cyclomedia-mapboard/cyclomedia-mapboard.js"></script>

    <!-- JS: Local -->
    <script src="//cdnjs.cloudflare.com/ajax/libs/accounting.js/0.4.1/accounting.min.js"></script>

    <!-- Appboard -->
    <script src="//unpkg.com/@cityofphiladelphia/phila-vue-datafetch@0.0.8/dist/phila-vue-datafetch.js"></script>
    <script src="//unpkg.com/@cityofphiladelphia/phila-vue-comps@0.0.9/dist/phila-vue-comps.js"></script>
    <script src="//unpkg.com/@cityofphiladelphia/appboard@0.0.11/dist/appboard.js"></script>


### Mapboard container

Before we start configuring a Mapboard, we'll need an empty DOM element for it to mount to. Add a tag like this wherever you'd like your Mapboard to appear:

    <div id="appboard"></div>

> You can use a different `id` and specify it in the config. See below for details.

## Initialization

Now that we've added the Mapboard JavaScript library to our HTML, we have access to the `Mapboard` global variable which allows us to create and configure the Mapboard itself. The basic pattern is:

    appboard.default({
      // config options will go here
    });

You can add that to your existing JavaScript, or create a new file (e.g. `mapboard.js`) and reference it in your HTML. Note that Mapboard won't initialize without some required options, so if you run that code you might get a few errors at this point.
