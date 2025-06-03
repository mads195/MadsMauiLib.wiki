
## Basic Usage
`<madsmauilib:LabelItem TextStart="Username" TextEnd="5" TextEndDisplayStyle="Badge" />
`
## Properties
Property | Type | Description
-- | -- | --
TextStart | string | The left-side label text.
TextStartColor | Color | Color of the start text.
TextStartFontAttributes | FontAttributes | Font style for start text (e.g., Bold, Italic).
TextEnd | string | The right-side label text or badge content.
TextEndColor | Color | Color of the end text.
TextEndFontAttributes | FontAttributes | Font style for end text.
TextEndDisplayStyle | DisplayStyle | Controls whether the end text shows as normal text or a badge. Values: Text, Badge.
TapCommand | ICommand | Command invoked when the control is tapped.
BackgroundColor | Color | Background color of the label container.
HighlightColor | Color | Optional highlight background (e.g., on interaction).
IconSource | string | Path or resource name of an optional icon shown beside TextEnd.
IconHeight | int | Height of the icon (default: 16).
IconWidth | int | Width of the icon (default: 16).
InternalPaddingStart | Thickness | Padding around the start label.
InternalPaddingEnd | Thickness | Padding around the end label or badge.
BadgePadding | Thickness | Padding around the label within the badge.

## Example
```
<madsmauilib:LabelItem
    TextStart="Downloads"
    TextStartColor="DarkBlue"
    TextEnd="12"
    TextEndColor="White"
    TextEndDisplayStyle="Badge"
    BackgroundColor="#333"
    IconSource="download.png"
    IconWidth="20"
    IconHeight="20"
    TextStartFontAttributes="Bold"
    TextEndFontAttributes="Bold" />
```