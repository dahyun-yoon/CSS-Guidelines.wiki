## Rule 

### Design for mail 
The place of the writing  to "google analytics campaign code" , "image alt", "mail title"
  * lib/Domi/Task/NotificationMail/Campaign.pm

#### Send test mail
  * carton exec -- perl -Ilib (test mail file directory) --definitive
  ** ex) t/01-unit/005x-domi-mailer-new_quickpoll_mail.t

#### To change test mail address

ex) please check the below

    my $mailer = Domi::Mailer->new({
        to => **c->param('report_mail_to'),**
        template => $tmpl,
        locale => $locale,
    });

    my $mailer = Domi::Mailer->new({
        to =>**'xxxx@yahoo.co.jp',**
        template => $tmpl,
        locale => $locale,
    });
----------------------------------------------------
###  image size for EVENT
  * facebook 400*400
  * mypage 1106 *160
  * mail 718 * XX

### Images management
  * when close the event delete the *event banner* only (normal conditon, close conditon) images directly 
  * award conditon banner type don't delete for a while.(because prizewinner notice page is not prepared yet.)
   * event banner type
    * normal conditon
    * close conditon 
    * award conditon

### Event banner directory
  * img/banner/(local_name)/(event_banner_images)
   * Date / Event / Event-name / Display place / Condition
   * open_1408_event_tutorial_mypage.png
   * close_1408_event_tutorial_mypage.png
   * award_1408_event_tutorial_mypage.png