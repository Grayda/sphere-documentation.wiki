Notes on things to do with making configuration "screens" for drivers...

To have a configuration for your driver, export with something like:

	// Provide configuration page (labs)
	d.Conn.MustExportService(&configService{d}, "$driver/"+info.ID+"/configure", &model.ServiceAnnouncement{
		Schema: "/protocol/configuration",
	})

When you want to save the configuration (set in your screens), use something like (d is the driver):

`	d.SendEvent("config", d.config)`

`DisplayIcon` should have a value from Font Awesome, without the "fa-" at the start.
E.g. to get the lightbulb icon, use `DisplayIcon: "lightbulb-o"` since there is a Font Awesome class called "fa-lightbulb-o".

See all the icons at: http://fortawesome.github.io/Font-Awesome/icons/

It appears that `DisplayClass` can have a value from Bootstrap's collection of btn-* without the "btn-" at the start, which is:
* default
* primary
* warning
* danger
* success
* info
* link (looks like text, not a button)
* lg (large)
* xs (small)
* block
Here's a screenshot of all these buttons from in Chrome browser:
![DisplayClass styles](http://i.imgur.com/KTKQjfL.png)

It seems that the class of `PrimaryAction` can't be changed.

TODO (hacking, updating UI code at https://github.com/ninjasphere/sphere-ui): 
 - make it so we can customise class of PrimaryAction
 - make OptionGroupOtion items selectable using space bar (as a 'real' HTML form would be)
 - make layout more flexible? (see questions at: https://discuss.ninjablocks.com/t/configuration-screens-tips-questions/3722)
 - I don't see a regular drop-down list (select / option in HTML) - make one