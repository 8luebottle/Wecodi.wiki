**A :** Admin <br>
**B :** Both  <br>
**U :** User  <br>

<table class="tableizer-table">
<thead><tr class="tableizer-firstrow"><th>A/U/B</th><th>Function</th><th>Apps</th><th>Class Name</th><th>Decorators</th></tr></thead><tbody>
 <tr><td>A</td><td>Write a post</td><td>articles</td><td>ArticleView</td><td>requires_logged_in</td></tr>
 <tr><td>A</td><td>Like count View</td><td>articles</td><td>LikeCountView</td><td>requires_admin</td></tr>
 <tr><td>A</td><td>Click count View</td><td>articles</td><td>ClickCountView</td><td>requires_admin</td></tr>
 <tr><td>A</td><td>Click/Unclick Like Button</td><td>articles</td><td>LikeView</td><td>requires_logged_in</td></tr>
 <tr><td>A</td><td>Delete a comment</td><td>comments</td><td>&nbsp;</td><td>requires_admin</td></tr>
 <tr><td>A</td><td>Blcok User's Comment</td><td>comments</td><td>&nbsp;</td><td>requires_admin</td></tr>
 <tr><td>A</td><td>Block User's List</td><td>users</td><td>BlockUserView</td><td>requires_admin</td></tr>
 <tr><td>A</td><td>User List</td><td>users</td><td>UserListView</td><td>requires_admin</td></tr>
 <tr><td>A</td><td>User Detail List</td><td>users</td><td>UserDetailListView</td><td>requires_admin</td></tr>
 <tr><td>A</td><td>User lists by Users status</td><td>users</td><td>UserStatusView</td><td>requires_admin</td></tr>
 <tr><td>B</td><td>Show All Articles </td><td>articles</td><td>ArticleView</td><td>x</td></tr>
 <tr><td>B</td><td>The Article View</td><td>articles</td><td>ArticleDetailView</td><td>requires_logged_in</td></tr>
 <tr><td>B</td><td>Show Artilces by. Tags & Categories</td><td>articles</td><td>ArticleSegmentaitionView</td><td>requires_logged_in</td></tr>
 <tr><td>B</td><td>Write a comment</td><td>comments</td><td>&nbsp;</td><td>requires_logged_in</td></tr>
 <tr><td>B</td><td>Update a comment</td><td>comments</td><td>&nbsp;</td><td>requires_logged_in</td></tr>
 <tr><td>B</td><td>View Profile</td><td>users</td><td>ProfileView</td><td>requires_logged_in</td></tr>
 <tr><td>B</td><td>Update Profile</td><td>users</td><td>ProfileView</td><td>requires_logged_in</td></tr>
 <tr><td>B</td><td>SignUp with Email</td><td>users</td><td>SignUpView</td><td>x</td></tr>
 <tr><td>B</td><td>LogIn with Email</td><td>users</td><td>LogInView</td><td>x</td></tr>
 <tr><td>U</td><td>Delete Own Comment</td><td>comments</td><td>&nbsp;</td><td>requires_logged_in</td></tr>
 <tr><td>U</td><td>Delete Account</td><td>users</td><td>DeleteUserView</td><td>requires_logged_in</td></tr>
 <tr><td>U</td><td>Login with KakaoTalk</td><td>users</td><td>KakaoLogInView</td><td>x</td></tr>
 <tr><td>U</td><td>Login with Facebook</td><td>users</td><td>FacebookLogInView</td><td>x</td></tr>
 <tr><td>U</td><td>Login with Google</td><td>users</td><td>GoogleLogInView</td><td>x</td></tr>
</tbody></table>`