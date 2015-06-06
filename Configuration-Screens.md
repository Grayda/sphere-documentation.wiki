Notes on things to do with making configuration "screens" for drivers...

DisplayIcon should have a value from fontawesome, without the "fa-" at the start.
E.g. to get the lightbulb icon, use `DisplayIcon: "lightbulb-o"` since there is a fontawesome class called "fa-lightbulb-o"

See all the icons at: http://fortawesome.github.io/Font-Awesome/icons/

To use the configuration, export with something like:

	// Provide configuration page (labs)
	d.Conn.MustExportService(&configService{d}, "$driver/"+info.ID+"/configure", &model.ServiceAnnouncement{
		Schema: "/protocol/configuration",
	})

It appears that `DisplayClass` can have a value from Bootstrap's collection of btn-* without the "btn-" at the start.
See https://gist.github.com/geksilla/6543145 (or other lists), but this includes:
.btn-default
.btn-primary
.btn-warning
.btn-danger
.btn-success
.btn-info
.btn-link
.btn-lg
.btn-xs
.btn-block
(perhaps some of these don't work)

It seems that the class of PrimaryAction can't be changed.