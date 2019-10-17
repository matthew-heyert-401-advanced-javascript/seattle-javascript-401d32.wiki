Data Model
	• Represents the framework of relationships between data in a database
	• A data model is just a shell until it is populated with data. 


Data Model
	• Three Stages
		○ Conceptual
			§ Set of squares connected by lines. Entity relationships. 
			§ Highly abstract, essentially absent data and easy to understand.
			§ Usually white-boarded, easily changed, enhanced
			§ No software required for creating a conceptual data model
		○ Logical 
			§ Expands the conceptual data model by adding detail
				□ Presense of attributes for each entity
					® Drawn above a line
				□ Key attributs and non-key attributes
					® Brawn below a line
			§ User friendly attribute names. Should be understandable by technical and nontechnical people.
			§ At this stage, this logical model should be database agnostic. Should be able to be built on any database
			§ As you build, becomes more difficult to edit.
				□ Software often used to build out logical models.
	
		○ Physical
			§ Entities referred to as tables
			§ Attributes referred to as columns
				□ Try to keep product columns as narrow as possible
			§ Compatible naming conventations
			§ Introduce concepts of data types
			§ Database specific and difficult for users to understand.
				□ Generally only share logical data models with the users.
			§ Difficult to enhance in comparison to the conceptual and logical data models

ADDITIONALLY, HERE IS A GOOD AND EASY TO UNDERSTAND OVERVIEW OF DATA MODELING
https://www.youtube.com/watch?v=RJ9TpkWKyU0
		
