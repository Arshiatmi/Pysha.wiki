## write_file(file_name ,text)

You Can Write Into A File :)

Args :

    file_name    ->    Target Fie Name

    text         ->    Target text

Returns True If Its Successfully Done, Else Return False

## read_file(file_name ,mode="s")

You Can Read Data From A File :)

Args :

    file_name

    mode(Default:'s') :   The Mode Can Be 's' Or 'l' Means List Or String.
                            If You Want To Get Output As String Mode 's' Will
                            Be Good For You And If You Want To Get As list
                            Mode 'l' Is Good For You.

Returns list of lines Of The File If mode Is 'l', string of lines If mode is 's'.

## append_file(file_name, text)

You Can Append to A File.

Args :

    file_name    ->    Target Fie Name

    text         ->    Target text

Returns True If Its Successfully Done, Else Return False

## create_dir(dir_name: str,create_parents=False)

Tries To Create A Directory.

Args :

    dir_name                      ->       Directory Name. You Can Pass An String Like 'test' Or 
                                        'test/test1/test2' For Directory. But If You Want To 
                                         Make Parents Too, You Have To Pass Next Argument Manually
                                         Too.


    create_parents(Default:False) ->        If Its False, Parents Will Not Be
                                          Created If They Are Not Exists. 
                                          And If Its True, Parents Will Be
                                          Created Too !

Returns True If Its Successfully Done, Else Return False

## rm_dir(dir_name, force=False)

Tries To Remove A Directory.

Args :

    dir_name ->  Directory Name. You Can Pass An String Like 'test' Or 
                   'test/test1/test2' For Directory. If You Want To Force
                   Remove That Childs Will Remove Too, Pass Next Argument
                   Manually.

    force(Default:False) ->  If Its False And If directory Has Childs,
                                Directory Won't Be Removed.But If Its False
                                Doesn't Matter What We Are Cold-Blood Murderes
                                And We Kill Them All :)

Returns True If Its Successfully Done, Else Return False
