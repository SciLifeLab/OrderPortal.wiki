  For an end-user to create an order, the admin will have to prepare a form.
  Like this:

  - Go to the [forms list page](/forms).
  - Click the button "Create form".
  - Fill in the title and description. These can be edited later.
  - Click "Save".

  Now add fields. A "group" field is a container for other fields, and does
  not contain a value of its own. The other types of fields are pretty
  self-explanatory.

  - Click "Create field".
  - Choose group. If no groups have been created, only the top level is
    available. This choice cannot be edited.
  - The identifier must be like a common programming language identifier:
    Begin with an alphabetical character, and then any number of alphanumerical
    and underscore characters. No blanks. It must be unique within the form.
    (We should agree on a convention for common fields in many forms here.)
  - The label is what is shown for the user. If none, then the identifer will
    be shown, somewhat prettified. Can be edited later.
  - The field can be made read-only for user, or invisible to the user.
  - The description is the help text visible to the user. Can be edited later.
  - Click "Save."
  - The field will be added below the others in its group. The placement in
    the group can be edited later.
  - If you make a mistake (giving wrong identifier, placing in wrong group,
    etc) you will probably have to delete the field and try again. Currently,
    only the label, access, placement and description can be edited later.
  - Conditional visibility is specified when editing a field. Currently,
    only a single value in another select field can be tested against.

  After having added some fields, it is possible to test what an order for it
  will look like: Click "Testing". This will allow only admins to create and
  edit orders for the form.

  Once done with testing, click "Pending" to allow editing of the form again.
  Any orders created while "Testing" will automatically be deleted.

  **Do not click "Enable"!** That will enable the form for users to create
  orders. This **cannot be undone!** So be sure that the form is OK before
  you do this.

  Currently, the site is in test mode. All forms and orders will be erased
  before going into production mode, so go wild.
