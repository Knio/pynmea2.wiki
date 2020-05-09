# How to extend pynmea2
## Why you are here
It is good to use pynmea2, if your device are using standard NMEA sentences or proprietary sentences already in pynmea2. But if you are reading the page, it means you encounter problems that some sentences are not supported. 

You could install pynmea2 from source and make your changes in it. The following sections shows how to do it. If you think your changes may benefit others, you can make pull request to the original repo. 

``` bash
pip install -e git+https://github.com/Knio/pynmea2.git
```

## Extending pynmea2

Many may not know, you can extend pynmea2 sentences in your own file or module.  That is creating a class extend `pynmea2.NMEASentence` and have a 'sentence_type' and list of 'fields'. You don't need install from source for pynmea2, this works with package install.

###  Add fields

Fields is the data separated by commas. Member 'fields' of `class NMEASentence` is a tuple of tuples, each sub-tuple representing a field. It can have 3 elements. The third one is optional.
 
1. The first is a description string, which can have space. 
1. The second is a attribute name this field mapping to, should all be lower cases, and connencted with underscore.
1. The third is a function, converting the field data string to other any data type. Numbers can use float or Decimal, functions from  `pynmea2.nmea_utils` can help, and you can also using a lambda function.

``` python
from pynmea2.nmea_utils import *
from decimal import Decimal
```

### Talker Sentence

For talker sentences, that is sentence not start with `P`, first two characters usually is `GP`, but can be any characters,  you need to create your class extending `pynmea2.TalkerSentence`

``` python
import pynmea2
from pynmea2 import TalkerSentence
from decimal import Decimal
from pynmea2.nmea_utils import *

class THS(TalkerSentence):
    fields = (
        ("Heading", "heading", Decimal),
        ("A", "A"),
    )
pynmea2.parse('$HETHS,141.10,A*18')
```

###  Proprietary Sentence
For proprietary sentences, that is sentences start with `P` then 3 characters of manufacturer code and then any data. You can read in code in `pynmea2\types\proprietary` folder to find examples. 

#### Case 1

In one typical case, there is nothing after manufacturer code and data after the first comma is the sentence type. For example, the sentence below is UBX00 type for u-blox device.
```
$PUBX,00,081350.00,4717.113210,N,00833.915187,E,546.589,G3,2.1,2.0,0.007,77.52,0.007,,0.92,1.19,0.77,9,0,0*5F
```  

To make this work, a class is extending `pynmea2.ProprietarySentence`. In the `__new__` function, combining the manufacturer code and second data makes the sentence_type, because the first data between manufacturer code and the first comma is empty. Data after the second one are the fields. Sub-classes need to have the same name as its 'sentence_type'. 

``` python
# pynmea2\types\proprietary\ubx.py 
class UBX(nmea.ProprietarySentence):
    sentence_types = {}

    def __new__(_cls, manufacturer, data):
        name = manufacturer + data[1]
        cls = _cls.sentence_types.get(name, _cls)
        return super(UBX, cls).__new__(cls)

    def __init__(self, manufacturer, data):
        self.sentence_type = manufacturer + data[1]
        super(UBX, self).__init__(manufacturer, data[2:])

class UBX00(UBX, LatLonFix):
    ...
```
#### Case 2
Sometimes, things after manufacturer code and before first comma makes the sentence type. Such as example below, shows 'PGRME' sentence.  If passing all data fields to class `__init__` function, the sub-type data should be the first field.

```python
# pynmea2\types\proprietary\grm.py
class GRM(nmea.ProprietarySentence):
    sentence_types = {}

    def __new__(_cls, manufacturer, data):
        name = manufacturer + data[0]
        cls = _cls.sentence_types.get(name, _cls)
        return super(GRM, cls).__new__(cls)

    def __init__(self, manufacturer, data):
        self.sentence_type = manufacturer + data[0]
        super(GRM, self).__init__(manufacturer, dat)

class GRME(GRM):
    fields = (
        ("Subtype", "subtype"),
    ...
```

### Case 3
Sometime, the thing after manufacturer code (3 characters) is fixed. This could be manufacturer want to use more than 3 characters for there code. All this fixed characters goes to data[0], and then data[1] determines sentence type.

Such as the `$PIXSE,STATUS, ` sentence shows below: 

``` python
## IXSE sentence
class IXS(ProprietarySentence):
    sentence_types = {}

    def __new__(_cls, manufacturer, data):
        name = manufacturer + data[0] + data[1]
        cls = _cls.sentence_types.get(name, _cls)
        return super(IXS, cls).__new__(cls)

    def __init__(self, manufacturer, data):
        self.sentence_type = manufacturer + data[0] +data[1]
        super(IXS, self).__init__(manufacturer, data[2:])


class IXSESTATUS(IXS):
    fields = (
        ("INS status 1", "status1", lambda data1: int(data1, 16)),
        ("INS status 2", "status2", lambda data1: int(data1, 16))
    )

pynmea2.parse('$PIXSE,STATUS,00001000,00000604*6C')
```

## Make change to regex of NMEASentence

There are 4 regex member of `pynmea2.NMEASentence`, 'sentence_re', 'talker_re', 'query_re', 'proprietary_re'. They are not constant, you can change them as needed by assigning new values. Apparently, You need some knowledges about regex, and can read the original ones for reference.  Don't be afraid to break compatibility with other classes, you can backup the original ones, and change back after.

For example, the code below allow optional comment at the end of sentence.

``` python
import pynmea2
import re
pynmea2.NMEASentence.sentence_re_backup = pynmea2.NMEASentence.sentence_re 
pynmea2.NMEASentence.sentence_re = re.compile(r'''
    # start of string, optional whitespace, optional '$'
    ^\s*\$?

    # message (from '$' or start to checksum or end, non-inclusve)
    (?P<nmea_str>
        # sentence type identifier
        (?P<sentence_type>

            # proprietary sentence
            (P\w{3})|

            # query sentence, ie: 'CCGPQ,GGA'
            # NOTE: this should have no data
            (\w{2}\w{2}Q,\w{3})|

            # taker sentence, ie: 'GPGGA'
            (\w{2}\w{3},)
        )

        # rest of message
        (?P<data>[^*]*)

    )
    # checksum: *HH
    (?:[*](?P<checksum>[A-F0-9]{2}))?

    # optional trailing whitespace and comments
    \s*.*[\r\n]*$
    ''', re.X | re.IGNORECASE)

pynmea2.parse('$GPGGA,134658.00,5106.9792,N,11402.3003,W,2,09,1.0,1048.47,M,-16.27,M,08,AAAA*60  #some white space and commnets')

pynmea2.NMEASentence.sentence_re = pynmea2.NMEASentence.sentence_re_backup

```
