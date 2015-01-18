Set application port to listen to designated port

>.set(‘port’, process.env.PORT || _YOUR_PORT_HERE_);

Allow incoming port _YOUR_PORT_HERE_ in aws by going to your instance, select security group and add rule.

