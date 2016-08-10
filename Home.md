Welcome to the Busroutes wiki!

1. Set up the workspace
2. Commit all the changes done by each individual

Github tutorial:

https://try.github.io/levels

JSON URLs:

From Adibatla : http://www.jsoneditoronline.org/?id=c6308483820ba7bd2eef6c054ade43fa

To Adibatla : http://www.jsoneditoronline.org/?id=b6d88fcb7d41bde87eaf3f16f79c4f94

MLab Mongodb url:C:\Program Files\MongoDB\Server\3.0\bin>mongoimport -h ds015335.mlab.com:15335 -
d busroutes -c busroutes -u siva -p siva --jsonArray D:\Busroutes.json

REST API URL:

http://vdesntcs0587:8095/sample/restApi/helloworld/place?place=Gachibowli Junction
https://d11980f8.ngrok.io/BusRoutesApi-0.0.1-SNAPSHOT/restApi/helloworld/xml

Create image from SVG:
http://picsvg.com/

Convert SVG to image:
http://www.zamzar.com/

Remove bachground image:
http://www169.lunapic.com/

Converting our angular app to android or iOS native application(Hybrid apps)

http://ionicframework.com/docs/v2/getting-started/installation/

https://scotch.io/tutorials/build-a-mobile-app-with-angular-2-and-ionic-2

Ionic tutorial:
http://ionicframework.com/docs/v2/resources/developer-tips/#using-genymotion-android

Maven project:

http://www.java4s.com/web-services/jersey-hello-world-example-using-jax-rs-specification/

Depolyment in Heroku:

https://devcenter.heroku.com/articles/java-webapp-runner

http://ec2-52-66-113-33.ap-south-1.compute.amazonaws.com:8080/BusRoutesApi-0.0.1-SNAPSHOT/restApi/helloworld/toadibatla?place=Gachibowli Junction

Facebook page access token:
EAAPgMxuXQUkBAHveZB5KDVbmZABbRz48oYiipsxKGePYOLFiCAvc5sTdZCpZAGomSE0ZCfiWZB13OgpgRhlI4A1ZANAnSpYVCBKdjcnQNcM3Vr8qekorRiXaWYeur97ln6gSNeB1tU8ZAk0Mjgk8AVtHNl3cunzsBdTF3d9mgXF5tgZDZD

Api.io callback url:
https://bots.api.ai/facebook/3e620096-84ce-4212-978c-0b170821574d/webhook
public class HelloWorld{

     public static void main(String []args){
        System.out.println("Hello World");
        System.out.println(distance(17.456294,78.367759,17.233333,78.55,"K"));
     }
     	private static double distance(double lat1, double lon1, double lat2, double lon2, String unit) {
		double theta = lon1 - lon2;
		double dist = Math.sin(deg2rad(lat1)) * Math.sin(deg2rad(lat2)) + Math.cos(deg2rad(lat1)) * Math.cos(deg2rad(lat2)) * Math.cos(deg2rad(theta));
		dist = Math.acos(dist);
		dist = rad2deg(dist);
		dist = dist * 60 * 1.1515;
		if (unit == "K") {
			dist = dist * 1.609344;
		} else if (unit == "N") {
			dist = dist * 0.8684;
		}

		return (dist);
	}

	/*:::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::*/
	/*::	This function converts decimal degrees to radians						 :*/
	/*:::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::*/
	private static double deg2rad(double deg) {
		return (deg * Math.PI / 180.0);
	}
	private static double rad2deg(double rad) {
		return (rad * 180 / Math.PI);
	}
}
