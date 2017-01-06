# Create records from CSV file
```py
import csv
from fulcrum import Fulcrum
from fulcrum.exceptions import NotFoundException

api_key = 'your_api_key'
form_id = 'your_form_id'
fulcrum = Fulcrum(key=api_key)
records = csv.reader(open('new-records.csv'), delimiter=',')

#### CSV format ###
#latitude,longitude,status,name,technician
#27.770787,-82.638039,Excellent,Fulcrum HQ,Bryan

# skip header
next(records, None)

# loop through CSV projects
for index, row in enumerate(records):
    # build record object
    record = {
        "record": {
            "form_id": form_id,
            "latitude": row[0],
            "longitude": row[1],
            "status": row[2],
            "form_values": {
                "925c": row[3],
                "784b": {
                    "choice_values": [row[4]]
                }
            }
        }
    }
    # create record
    fulcrum.records.create(record)
    print 'Record ' + str(index) + ' successfully created!'
```

# Update records from CSV file
```py
import csv
from fulcrum import Fulcrum
from fulcrum.exceptions import NotFoundException

api_key = 'your_api_key'
form_id = 'your_form_id'
fulcrum = Fulcrum(key=api_key)
updates = csv.reader(open('records-to-update.csv'), delimiter=',')

#### CSV format ###
#fulcrum_id,latitude,longitude,status,name,technician
#d59139d1-9551-4e59-a1eb-8fa29323850f,27.770787,-82.638039,Excellent,Fulcrum HQ,Bryan

# skip header
next(updates, None)

# loop through CSV records
for row in updates:
    # fetch existing record (first column must contain fulcrum_id)
    try:
        data = fulcrum.records.find(row[0])
    except NotFoundException:
        print 'No record found with id ' + row[0]
        continue

    # update fields with CSV values
    data['record']['latitude'] = row[1]
    data['record']['longitude'] = row[2]
    data['record']['status'] = row[3]
    data['record']['form_values']['925c'] = row[4]
    data['record']['form_values']['784b'] = {"choice_values": [row[5]]}

    # send updates back to Fulcrum
    record = fulcrum.records.update(row[0], data)
    print 'Record ' + row[0] + ' successfully updated!'
```

# Delete records from CSV file
```py
import csv
from fulcrum import Fulcrum
from fulcrum.exceptions import NotFoundException

api_key = 'your_api_key'
fulcrum = Fulcrum(key=api_key)
deletes = csv.reader(open('records-to-delete.csv'), delimiter=',')

#### CSV format ###
#fulcrum_id
#d59139d1-9551-4e59-a1eb-8fa29323850f

# Skip the file header in csv
next(deletes, None)

# Loop through rows in csv
for row in deletes:
    # First column must contain fulcrum_id
    record_id = row[0]

    # Try to delete record, but continue looping if not found
    try:
        fulcrum.records.delete(record_id)
    except NotFoundException:
        print('No record found with id ' + record_id)
        continue

    print('record ' + record_id + ' successfully deleted!')
```
