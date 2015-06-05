Notes on things to do with making configuration "screens" for drivers...

DisplayIcon should have a value from fontawesome, without the "fa-" at the start
E.g. to get the lightbulb icon, use `DisplayIcon: "lightbulb-o"` since there is a fontawesome class called "fa-lightbulb-o"

See all the icons at: http://fortawesome.github.io/Font-Awesome/icons/

To use the configuration, export with something like:

	// Provide configuration page (labs)
	d.Conn.MustExportService(&configService{d}, "$driver/"+info.ID+"/configure", &model.ServiceAnnouncement{
		Schema: "/protocol/configuration",
	})

TODO: find list of `DisplayClass` values