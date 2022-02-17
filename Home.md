# Welcome to the Maryland wiki!

## Information on database setup for install

<pre>
CREATE TABLE `signatures` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `VTRID` int(11) NOT NULL,
  `VoterList_table` varchar(50) NOT NULL DEFAULT 'VoterList',
  `ip_address` varchar(200) NOT NULL,
  `date_of_birth` varchar(200) NOT NULL,
  `date_time_signed` datetime NOT NULL,
  `just_date` date NOT NULL,
  `petition_id` int(11) NOT NULL,
  `signed_name_as` varchar(250) NOT NULL,
  `signed_name_as_circulator` varchar(250) NOT NULL,
  `contact_phone` varchar(250) NOT NULL,
  `shared_email` varchar(300) NOT NULL,
  `signature_status` varchar(250) NOT NULL,
  `printed_status` varchar(250) NOT NULL,
  `bot_check` text NOT NULL,
  `php_session_id` varchar(100) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=10519 DEFAULT CHARSET=latin1
</pre>