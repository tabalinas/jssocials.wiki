Create a button to show the Social-Links container using jQuery .click(), above (above just in this case, change top CSS property if you need) the #share container, Font Awesome icons (http://fontawesome.io/icons/):

    <!-- HTML-->

    <!--this is the trigger -->
    <div id="rrss-trigger"><i class="fa fa-share-alt" aria-hidden="true"></i></div>

    <!--the plugin container -->
    <div id="share"></div>


     // JS - jQuery
     
    // get the html content of the trigger and change font-awesome class on click (notice we’re using font awesome, change class name to suit your needs)

    var icon = $('#rrss-trigger i');
    $('#rrss-trigger').click(function () {
        icon.toggleClass('fa-share-alt').toggleClass('fa-times');
        $('#share').toggle(100);
    });



   // go back to initial icon if user clicks outside the social container (!important: I'm using the html5 <main> and <footer> tag, because it suits my needs, check what you need and change it!)

    $('main, footer').click(function () {
        if (icono.hasClass('fa-times')) {
            $(icono).removeClass('fa-times').addClass('fa-share-alt');
            $('#share').toggle(100);
        }
    });



// go back to initial status/icon if user press ESC

    $(document).on('keydown', function (e) {
        if (e.keyCode === 27) {
            if (icono.hasClass('fa-times')) {
                $(icono).removeClass('fa-times').addClass('fa-share-alt');
                $('#share').toggle(100);
            }
        }
    });



=====================================

Use just LESS or CSS but not both!
   

// Styles - This is the LESS/CSS you could use, for example…


// LESS

//variables:
@red:#use_your_own;
@blue:#use_your_own;
@yellow:#use_your_own;

// Styles for the social container

#rrss-trigger {
    position: fixed;
    z-index: 999;
    right: 7px;
    padding: 15px;
    cursor: pointer;
    i {
        width: 1em;
        vertical-align: middle;
        font-size: 1.5em;
        color:@blue;
        text-shadow: 0px 0px 20px rgba(255, 255, 255, 0.5);
    }
}

// Styles for the social share icons. We need the ‘display none’ for the jQuery toogle() method;

#share {
    display: none;
    position: fixed;
    z-index: 999;
    right: 13px;
    top:40px;
    padding: 5px;
    .jssocials-share-link {
        border: none;
        color: @blue;
        padding: .5em 0.1em @imp;
        &:hover {
            color:@red;
        }
        .fa.fa-facebook.jssocials-share-logo {
            padding-right: 6px;
        }
        .fa.fa-at.jssocials-share-logo {
            padding-left: 4px;
        }
    }
    .jssocials-shares {
        background: @yellow;
        border-radius: 6px;
        .sombra-sm;
        padding: 2px 0;
    }
    .jssocials-share {
        display: block @imp;
        text-align: center;
    }
}




// CSS. Remember to change color less variables :)

//RRSS
#rrss-trigger {
    position: fixed;
    z-index: 999;
    right: 7px;
    padding: 15px;
    cursor: pointer;
}
#rrss-trigger i {
        width: 1em;
        vertical-align: middle;
        font-size: 1.5em;
        color:@blue;
        text-shadow: 0px 0px 20px rgba(255, 255, 255, 0.5);
}
#share {
    display: none;
    position: fixed;
    z-index: 999;
    right: 13px;
    top:40px;
    padding: 5px;
    
                
    }
#share .jssocials-shares {
        background: @yellow;
        border-radius: 6px;
        .sombra-sm;
        padding: 2px 0;
    }
#share .jssocials-share {
        display: block @imp;
        text-align: center;
}
#share .jssocials-share-link {
        border: none;
        color: @blue;
        padding: .5em 0.1em @imp;
}
#share .jssocials-share-link:hover {
	color:@red;
}
#share .fa.fa-facebook.jssocials-share-logo {
        padding-right: 6px;
}
#share .fa.fa-at.jssocials-share-logo {
	padding-left: 4px;
}




