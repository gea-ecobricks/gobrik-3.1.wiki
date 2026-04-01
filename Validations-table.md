## Overview



# Validations Table


## `tb_validations`

A table containing the criteria for validation of an ecobrick. There will be one record per ecobrick, and they are created on first validation of an ecobrick. 
There are a number of questions which the validator answers. Some are the requirements that all valid ecobricks must meet, eg clean plastic, correct density range, correct top. Some are information about the ecobrick such as bottom colour.
Provided the criteria are met, the algorithm value will allow the ecobrick to be recorded as authenticated. This value is based across the 3 validations that are carried out by 3 separate validators.

``` sql

`CREATE TABLE `tb_validations` (
  `Ecobrick` varchar(8) DEFAULT NULL,
  `Date/Time Made` varchar(18) DEFAULT NULL,
  `Authenticator version used` varchar(26) DEFAULT NULL,
  `Recorded Maker of Ecobrick` varchar(38) DEFAULT NULL,
  `Validation Scoring Algorithm` varchar(28) DEFAULT NULL,
  `Recorded Weight` varchar(15) DEFAULT NULL,
  `Recorded Color` varchar(24) DEFAULT NULL,
  `Recorded Serial` varchar(15) DEFAULT NULL,
  `Can one main ecobrick be clearly seen in the photo?` varchar(51) DEFAULT NULL,
  `Does it appear the ecobrick is made with used clean dry plastic?` varchar(66) DEFAULT NULL,
  `Confirmation of Clean Plastic` varchar(29) DEFAULT NULL,
  `Is the serial no clearly & physically inscribed on the ecobrick?` varchar(70) DEFAULT NULL,
  `Confirmation of serial attachment` varchar(33) DEFAULT NULL,
  `How is the serial inscribed on the bottle?` varchar(43) DEFAULT NULL,
  `Confirmation on Inscription Method` varchar(34) DEFAULT NULL,
  `What deliberate color was given to the bottom of the ecobrick?` varchar(67) DEFAULT NULL,
  `Confirmation of Bottom Color` varchar(28) DEFAULT NULL,
  `What is the serial number inscribed on this ecobrick?` varchar(53) DEFAULT NULL,
  `Confirmation on Serial matching` varchar(31) DEFAULT NULL,
  `What is the recorded weight of the ecobrick?` varchar(44) DEFAULT NULL,
  `Confirmation of Weight` varchar(22) DEFAULT NULL,
  `Is the ecobrick sealed with a screw top cap?` varchar(44) DEFAULT NULL,
  `Confirmation on Cap Type` varchar(24) DEFAULT NULL,
  `Has the label been removed from the ecobrick?` varchar(45) DEFAULT NULL,
  `Confirmation on label removed` varchar(29) DEFAULT NULL,
  `=== FINAL PAGE ===` varchar(18) DEFAULT NULL,
  `Is this a reasonable volume for this ecobrick's bottle?` varchar(55) DEFAULT NULL,
  `Conf of Reasonable Volume` varchar(25) DEFAULT NULL,
  `How densely packed is the ecobrick?` varchar(35) DEFAULT NULL,
  `Confirmation on densely packed` varchar(30) DEFAULT NULL,
  `Is the calculated density within 0.33g/ml and 0.8g/ml?` varchar(67) DEFAULT NULL,
  `Confirmation on Density in Range` varchar(32) DEFAULT NULL,
  `Validations Counter Field` varchar(25) DEFAULT NULL,
  `Validator no 1` varchar(18) DEFAULT NULL,
  `Validator No2` varchar(21) DEFAULT NULL,
  `Validator no3` varchar(17) DEFAULT NULL,
  `Transaction` varchar(29) DEFAULT NULL,
  `Authenticated yet?` varchar(18) DEFAULT NULL,
  `All of GoBrik` varchar(13) DEFAULT NULL,
  `25% Valuation of preset ecobrick value` varchar(38) DEFAULT NULL,
  `Central Reserve Balance + Full Brik value` varchar(41) DEFAULT NULL,
  `Valuation for Central Reserve (Hardcoded at 25%)` varchar(48) DEFAULT NULL,
  `! New Central Reserve Balance with valuation added` varchar(50) DEFAULT NULL,
  `Validation Status` varchar(17) DEFAULT NULL,
  `Real Count Formula` varchar(18) DEFAULT NULL,
  `Validation Name` varchar(38) DEFAULT NULL,
  `Preset Ecobrick Value` varchar(21) DEFAULT NULL,
  `Preset Central Balance` varchar(22) DEFAULT NULL,
  `!!! Language of Validator 1` varchar(27) DEFAULT NULL,
  `Star Rating` varchar(11) DEFAULT NULL,
  `Preset 25% Valuation of an Ecobrick` varchar(35) DEFAULT NULL,
  `Validator 1 Preset Language` varchar(27) DEFAULT NULL,
  `Validator 3 Preset Language` varchar(27) DEFAULT NULL,
  `Validator 2 Preset Language` varchar(27) DEFAULT NULL,
  `Validator 1 Send Validation Notification` varchar(40) DEFAULT NULL,
  `Validator 2 Send Validation Notification` varchar(40) DEFAULT NULL,
  `Validator 3 Send Validation Notification` varchar(40) DEFAULT NULL,
  `Deleteable` varchar(10) DEFAULT NULL,
  `??? No Show Validation Count from Ecobrick` varchar(42) DEFAULT NULL,
  `New Plastic for Sale Balance` varchar(28) DEFAULT NULL,
  `Preset Central Plastic for Sale Balance` varchar(39) DEFAULT NULL,
  `What kind of Ecobrick is this?` varchar(30) DEFAULT NULL,
  `No Show Count  Setfrom Ecobrick` varchar(31) DEFAULT NULL
) ENGINE=MyISAM DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci`
