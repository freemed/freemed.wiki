**FreeMED** uses [Mirth Connect](https://www.mirth.com/Products-and-Services/Mirth-Connect), which is open source and freely available. (Source is available [here](https://www.mirthcorp.com/community/fisheye/browse/Mirth)).

# Import

## Implementation

To implement import, defined a class in the [``org.freemedsoftware.core``](https://github.com/freemed/freemed/tree/master/lib/org/freemedsoftware/core)
descended from [``Handler_HL7v2``](https://github.com/freemed/freemed/blob/master/lib/org/freemedsoftware/core/Handler_HL7v2.class.php). (Use ``Handler_HL7v2`` as a reference, as it has a number of helper functions.)

Use [``Handler_HL7v2_A04``](https://github.com/freemed/freemed/blob/master/lib/org/freemedsoftware/core/Handler_HL7v2_A04.class.php) and [``Handler_HL7v2_A08``](https://github.com/freemed/freemed/blob/master/lib/org/freemedsoftware/core/Handler_HL7v2_A08.class.php) as references.

The class name format is ``Handler_HL7v2_MESSAGETYPE``.

# Export

## Implementation

To implement export, create a class in the [``org.freemedsoftware.core``](https://github.com/freemed/freemed/tree/master/lib/org/freemedsoftware/core) namespace descended from [``org.freemedsoftware.core.Generator``](https://github.com/freemed/freemed/blob/master/lib/org/freemedsoftware/core/Generator.class.php). An example would be [``org.freemedsoftware.core.Generator_HL7v2_A04``](https://github.com/freemed/freemed/blob/master/lib/org/freemedsoftware/core/Generator_HL7v2_A04.class.php). This should generate and return the proper message for the message type. The class name format is ``Generator_PROTOCOL_MESSAGETYPE``.

To trigger the message generation from an add or modify action, add something like this to the ``add_post`` or ``mod_post`` method of the module in question:

                $m = CreateObject( 'org.freemedsoftware.core.Generator_HL7v2_A04' );
                $mirth = CreateObject( 'org.freemedsoftware.core.MirthExport' );
                if ($m) {
                        $out = $m->generate( $id );
                        $mirth->SendMessage( $out );
                }

This will generate a message of the specified type whenever the [``MirthExport``](https://github.com/freemed/freemed/blob/master/lib/org/freemedsoftware/core/MirthExport.class.php) configuration options have been set up properly.