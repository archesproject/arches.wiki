# Arches v4 Data Model

## Differences from V3
* What we call groups in Arches v3 .arches file will now be stored as tile data in the tile table.
* Parenttileid will allow you to group tiledata. This allows for recursive relations within the tile table.
* For simplicity we also eliminated the card group table. Now cards that are grouped all have the same parentcardid in the card table. This also allows for recursive relationships within the card table.

## Visual Data Model
[[[images/Arches4_ERD_20160310.jpg]]](https://raw.githubusercontent.com/wiki/archesproject/arches/images/Arches4_ERD_20160310.jpg)

## app.ResourceClass
    Id                  UUID
    Name                Text
    Description         Text
    NodeId              UUID


## -app.Node (Graph context sensitive)
    Id                  Text
    Name                Text
    Version             Int
    IsTopNode           Boolean // maybe don't need
    IsActive            Boolean
    Status              Text // public, private, provisional
    GroupId             UUID
    CRMClass            Text // or UUID
    DataType            Text // nullable
    Validation          Text // regex
    AllowMultiple       Int // 0, 1, n ???
    InputLabel          Text
    InputMask           Text


## BranchMetadata
    BranchID            UUID
    Author
    Name
    NodeId              UUID // for top node of branch


## app.Edge:
    Id                  UUID
    DomainNodeId        UUID
    RangeNodeId         UUID
    CRMProperty         Text


## app.Form:
    Id                  UUID
    Name                Text
    Version             Int
    Title               Text
    SubTitle            Text


## app.ResourceClassForms:
    ResourceClassId     UUID
    FormId              UUID


## app.Card:
    Id                  UUID
    Name                Text
    HTMLTemplate        pointer to a file?
    Title               Text
    SubTitle            Text


## app.CardGroup:
    Id                  UUID
    Name                Text
    Title               Text
    SubTitle            Text
    NodeId              UUID


## app.CardGroupCards:
    Id                  UUID
    CardGroupId         UUID
    CardId              UUID


## app.Widget:
    Id                  UUID
    Name                Text
    Version             Int
    DefaultLabel        Text // inherits from node when paired in a card
    DefaultMask         Text // inherits from node when paired in a card


## app.FormCards:
    Id                  UUID
    FormId              UUID
    CardId              UUID


## app.CardNodeWidget:
    Id                  UUID
    CardId              UUID
    NodeId              UUID
    WidgetId            UUID


## data.TileInstance:
    Id                  UUID
    ResourceInstanceId  UUID // created here and repeated for each record that references the same resource
    ResourceTypeId      UUID
    TileInstanceParent  UUID // or null if no parent
    CardId              UUID // I don't know about this ??
    TileData            JSON // use this or tables of the form below

    // To save file data using underlying "storage class"
    >>> from django.core.files.uploadedfile import SimpleUploadedFile
    >>> from django.core.files.storage import default_storage
    >>> subdir = 'files'
    >>> f = SimpleUploadedFile('test file', 'hello there')
    >>> default_storage.save(subdir + '/test file', f)
    u'files/test file'
    >>> default_storage.open(subdir + '/test file')
    <File: /...../arches/uploadedfiles/files/test file>
    >>> default_storage.save(subdir + '/test file', f)
    u'files/test file_1'
    >>> default_storage.delete(subdir + '/test file')

    >>> f = SimpleUploadedFile('test file blajda', 'hello there')
    >>> default_storage.save(None, f)
    u'test file blajda'


OR

## data.NodeInstance:
    Id                  UUID
    NodeId              UUID
    TileInstanceId      UUID            


## data.Strings:
    NodeInstanceId      UUID
    Value               Text

## data.Numbers:
    NodeInstanceId      UUID
    Value               Text
