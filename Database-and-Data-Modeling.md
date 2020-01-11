Current, or "version 1.0", data structure is extraordinarily simple; Flat `file` table and `teacher` lookup table for those users who wish (or have wished) to be identified as teachers. There is also one foreign key relation between `file` (`owner` -column) and `teacher` (`uid` -column), assigning each file an ownership.

## file.owner

Foreign key reference to `teacher` table, identifying the owner of the image file. Cannot be changed via UI (for obvious reasons), but administration/support can modify database with DB tools, if need arises.

## file.downloadable_to

| Value        | Description                                                             |
|:-------------|:------------------------------------------------------------------------|
| `anyone`     | Anyone (even those not authenticated) can download the file.            |
| `student`    | Downloadable to students and teachers.                                  |
| `teacher`    | Downloadable only to teachers (template images or such).                |
| `nobody`     | File is unavailable.                                                    |


# Idea: Uses -link table

It might be useful to allow teachers to link their courses to certain virtual machine images, thus indicating that they are using the image and preventing it from being deleted unexpectedly. This would add `course` lookup table and linking table `uses_for` which foreign key references `file`, `teacher` and `course`.

**This is not acceptable** while the `file` table attribute `downloadable_to` allows the owner to set or restrict the availability of the file, thus potentially preventing the students of another teacher to actually download the linked image file.

**Potential solution** could be to *clone* an image. This would NOT be a copy, but a hard-link with its own `file` table row. This way it is the same image - and since **images are NEVER updated**, stable for the other teachers making a hard-link clones. These save disk space (only one actual instance) but still allow teacher/owner specific metadata, such as availability.

