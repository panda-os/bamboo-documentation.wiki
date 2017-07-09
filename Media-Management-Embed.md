# Embedding the Media Management UI into a web page
## Step 1 - Obtain an authentication Token
Please go to our [Authentication Wiki Page](Authentication), where you can find detailed instructions on Authenticating with Bamboo and retrieving your authentication token.

## Step 2 - Output the script
Include the following script on your page

    <div id="widget" style="height: 900px;"></div>
    <script>function pWidgetReady() {
            var widClass = new pWidgetClass();
            pWidget = {elementId: 'widget', widgetId: 'embed-mymedia', module: 'mymedia', token: '{yourToken}'};
            widClass.init(false, pWidget);
        }</script>
    <script src="https://your-bamboo-url.bamboo-video.com/pWidget.js" type="text/javascript"></script>