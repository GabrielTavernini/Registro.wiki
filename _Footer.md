Developed and Designed by Gabriel Tavernini /* remove_action( 'genesis_footer', 'genesis_do_footer' ); */
add_action( 'genesis_footer', 'jivedig_custom_footer', 5 );
function jivedig_custom_footer() {
  echo '<div class="social-icons">';
		echo '<ul>';
			echo '<li><a href="https://www.facebook.com/jivetheuniversal"><i class="icon-facebook"></i></a></li>';
			echo '<li><a href="https://twitter.com/jivedig"><i class="icon-twitter"></i></a></li>';
			echo '<li><a href="https://plus.google.com/112653486711160141775/"><i class="icon-google-plus"></i></a></li>';
		echo '</ul>';
	echo '</div>';
}