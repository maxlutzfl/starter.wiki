# Link to address/directions
```
https://www.google.com/maps/dir//[address_goes_here]
```

# Get static map image URL
```
$map_data = get_post_meta($post->ID, 'map', true);
$google_maps = 'https://maps.googleapis.com/maps/api/staticmap';
$map_args = array(
	'center' => $map_data['address'],
	'zoom' => '16',
	'size' => '500x410',
	'maptype' => 'roadmap',
	'markers' => 'color:red|' . $map_data['lat'] . ',' . $map_data['lng'],
	'key' => get_google_maps_api_key(), 
);
```