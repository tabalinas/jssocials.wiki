Create a button to show the Social-Links container, using jQuery .click(), below (below just in this case, change top CSS property if you need) of the #share container, Font Awesome icons (http://fontawesome.io/icons/):

    <! //commented on your HTML-->

    <! // commented - this is the trigger -->
    <div id="rrss-trigger"><i class="fa fa-share-alt" aria-hidden="true"></i></div>

    <! // commented - the plugin container -->
    <div id="share"></div>


     / commented -  on your JS - jQuery - Scripts
     
    / commented -  get the html content of the trigger and change font-awesome class on click (notice again we’re using font awesome, change class name to suit your needs)

    var icon = $('#rrss-trigger i');
    $('#rrss-trigger').click(function () {
        icon.toggleClass('fa-share-alt').toggleClass('fa-times');
        $('#share').toggle(100);
    });



   /  commented -  go back to initial icon/CSS class if user clicks outside the social container (!important: we're using the html5 <pre><main></pre> and <pre><footer></pre> tag, because it suits our needs, check what you need and change it! Remember this example is based on Font Awesome CSS classes, but should work for all CSS classes in project)

    $('main, footer').click(function () {
        if (icon.hasClass('fa-times')) {
            $(icon).removeClass('fa-times').addClass('fa-share-alt');
            $('#share').toggle(100);
        }
    });



/ commented -  go back to initial status/icon if user press ESC

    $(document).on('keydown', function (e) {
        if (e.keyCode === 27) {
            if (icon.hasClass('fa-times')) {
                $(icon).removeClass('fa-times').addClass('fa-share-alt');
                $('#share').toggle(100);
            }
        }
    });



====================================
   

/ commented  -  Styles - This is the LESS/CSS you could use… 
/ commented  -  Use just LESS or CSS but not both!


/* ============ LESS ====================== */

//variables (use the @names you want):
@red:#use_your_own_Hex_or_rgb_or_rgba;
@blue:#use_your_own_Hex_or_rgb_or_rgba;
@yellow:#use_your_own_Hex_or_rgb_or_rgba;

// Styles for the social container. Top-right positioned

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
        color:blue;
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



/* ======  CSS  ———  !Remember to change the color less variables to something real ====== */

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
        color:blue;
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
        background: yellow;
        border-radius: 6px;
        .sombra-sm;
        padding: 2px 0;
}

#share .jssocials-share {
        display: block;
        text-align: center;
}

#share .jssocials-share-link {
        border: none;
        color: blue;
        padding: .5em 0.1em;
}

#share .jssocials-share-link:hover {
	color:red;
}

#share .fa.fa-facebook.jssocials-share-logo {
        padding-right: 6px;
}

#share .fa.fa-at.jssocials-share-logo {
	padding-left: 4px;
}
