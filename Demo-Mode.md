<img src="https://trello-attachments.s3.amazonaws.com/50006d110ad48e941e8496d2/57f35deabeb50ac833ba74dc/75452aaedde5ac9bff03e46abd509243/Bildschirmfoto_2016-10-04_um_10.36.25.png" width="50%">

In demo mode, sensitive data is obscured via css. This is useful for live demos, screen sessions, screenshots and demo videos.

## How to enable demo mode

Just add `?demo_mode=true` to any url.

Demo mode stays enabled until deactivated by `?demo_mode=false`.

## How to obscure additional stuff.

Either, add a css definition to [app/assets/stylesheets/your_platform/demo_mode.css.sass](https://github.com/fiedl/your_platform/blob/master/app/assets/stylesheets/your_platform/demo_mode.css.sass),

or add the `.obscure-in-demo` css class to the object to obscure in the view.

## See also

* https://trello.com/c/RvR1oeSs/1048-demomode (Internal)