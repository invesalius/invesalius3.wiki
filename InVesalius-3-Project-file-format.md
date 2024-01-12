## Sample

### main.plist

```python
{
'format_version': 1.1,
'invesalius_version': '3.1.99998',
'date': '2024-01-12T12:18:18.354243',
'compress': False,

'name': 'InVesaliuus MRI T1',
'modality': 'MR',
'orientation': 3,
'window_level': 178.277075381679,
'window_width': 309.990458015267
'scalar_range': [0, 3826],
'spacing': [0.9992523193359943, 1.0, 1.0],
'affine': '',

'matrix': {
    'dtype': 'int16',
    'filename': 'matrix.dat',
    'shape': [256, 256, 180]
},

'masks': {
    '0': 'mask_0.plist'
},

'measurements': 'measurements.plist',

'surfaces': {
    '0': 'surface_0.plist'
},

'annotations': {},
}
```

### mask_0.plist
```python
{
 'index': 0,
 'name': 'Máscara 1',
 'colour': [0.33, 1, 0.33],
 'edited': True,
 'edition_threshold_range': [0, 3826],
 'mask_file': 'mask_0.dat',
 'mask_shape': [257, 257, 181],
 'opacity': 0.4,
 'threshold_range': [226, 3071],
 'visible': True
}
```

### surface_0.plist

```python
{
 'index': 0,
 'name': 'Superfície 1',
 'colour': [0.33, 1, 0.33],
 'area': 78623.33429300462,
 'polydata': 'surface_0.vtp',
 'transparency': 0.0,
 'visible': True,
 'volume': 1291923.597585425
}
```