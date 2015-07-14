# Adding Comments to Posts

## When do we use a nested resource?

If a resource only makes sense in relation to its "parent", it probably should be nested under it.

Another example: movies and reviews. You would not have a review without the movie that it is associated with, so you'd want reviews to be nested under movies.

If you want to view all the reviews for the 1st movie in a database, it would make sense to go to this url:

`/movies/1/reviews`

If you wanted to edit a particular review, what would be the RESTful route for this? (`/movies/:id/reviews/:id/edit`)

**Run `rake routes` and look at the existing routes in the blog app - why aren't tags nested under posts? Discuss the difference between tags and comments with relation to posts. Nesting implies a `belongs_to` relationship, but tags and posts are many to many.**


## Creating the Schema for Comments

### 1) migration
- content (text)
- post_id (because it belongs to the post)
- user_id (because it belongs to a user)

### 2) associations in models
The next error is a capybara error but we still need to add the associations to the models before working on controllers and views.

### 3) validations and `dependent: :destroy`

Let's make sure comments cannot be created without content, and that when a post is destroyed, all of its associated comments are destroyed along with it:

```ruby
class Comment < ActiveRecord::Base
  belongs_to :user
  belongs_to :post

  # add this line:
  validates_presence_of :content
end


class Post < ActiveRecord::Base
  belongs_to :user
  has_many :post_tags
  has_many :tags, :through => :post_tags
  accepts_nested_attributes_for :tags, reject_if: lambda {|attributes| attributes['name'].blank?}
  validates_presence_of :name, :content
  
  # add this line:
  has_many :comments, dependent: :destroy
end
```

## Nested Routes
We know we want nested routes with comments under posts. How do we create this in our routes file? Look at [the documentation](http://guides.rubyonrails.org/routing.html#nested-resources).

What routes do we need for comments? Are we ever going to go to a comment show page? Where will comments live? Will users be editing their comments? For now, we just need `create`. The comments for a post will appear on the post show page, as will the form for creating a new comment for a post.

```ruby
  resources :posts do
    resources :comments, only: [:create]
  end
```

As soon as we change the route file, we should `rake routes` to make sure we got the routes we wanted. Here's the one we just created:

`post_comments POST   /posts/:post_id/comments(.:format) comments#create`

## Controller

We need a `create` action in the `CommentsController` so this route will have somewhere to go. As it turns out, we need a new controller for comments.

`rails g controller comments --no-test-framework`

Let's just add a `create` action with a `binding.pry` for now so we will be able to look at params once our form gets submitted.

## View

Time to make the form. Talk about the user experience for creating comments - what view does this form belong in? Since we want to allow users to comment on a post they are currently looking at, it makes sense to put the form on the post show page.

### The Form

In `app/views/posts/show` we will make a form to create comments for the current post we're looking at.

What kind of form helper do we want?

Review `form_tag` vs `form_for` - we use `form_tag` when we do not have an object to build the form around (for example a search form), but when we have objects to build the form around we use `form_for`.

In the case of a `form_for` creating a post, we can just use `form_for @post`. Now, we need to tell Rails that this form is for a comment that is nested under this post. How do we do this?

```
<%= form_for ([@post, Comment.new]) do |f| %>

<% end %>
```

Let's run the server so we can examine the form that we are building in the browser, inspect the elements, and see what's going on. Even with an empty `form_for` element, when we inspect the page we can see the form in the html (though it does not show on the page).

Let's break down the code that we used to create this form so far.

- `form_for` is taking in one argument, an array.
- the array contains two objects: the post that we are creating a new comment for, and the new comment itself to build the form around.

**Question: Why do we need `@post` here? Without `@post`, where would the form be going (what would be the `action`)?** 

Show that when we pass in only the new comment, Rails throws an error: `undefined method 'comments_path'`.

When Rails sees the arguments to `form_for`, it infers the route from what it sees. So if it only sees `Comment.new`, it assumes we are posting to `/comments`. When we pass in `[@post, Comment.new]`, Rails infers that the route we are `POST`ing to is `/posts/#{@post.id}/comments`. It's like giving your form "envelope" the full address it needs to send the information to the right place.

Let's build out the form.

```ruby
<h3>Comment on This Post</h3>
<%= form_for [@post, Comment.new] do |f| %>
  <%= f.label :content %><br>
  <%= f.text_area :content %><br>
  <%= f.submit %>
<% end %>
```

## Dealing with Params

Let's fill out the form and submit it so we can look at params in the controller:

```
[1] pry(#<CommentsController>)> params
=> {"utf8"=>"✓",
 "authenticity_token"=>"wz95EcA1y2PKhSigcvct/QWSJ5S1pMAFKtJ6YJpd79l74MYIjLdiui7dtX54U7YALguhAkUHjfWJm4wefLgbHQ==",
 "comment"=>{"content"=>"test comment"},
 "commit"=>"Create Comment",
 "controller"=>"comments",
 "action"=>"create",
 "post_id"=>"1"}
```

We've got everything we need, the `:content` is nested under `:comment` and the post_id is another top level key that we can access as `params[:post_id]`.

Here's what we might try to do:

```ruby
class CommentsController < ApplicationController
  def create
   # this isn't going to work, we'll talk about why
    @comment = Comment.new(params[:comment])
    @comment.post_id = params[:post_id]
    @comment.save
    redirect_to post_path(@comment.post)
  end
end
```
The code above seems pretty logical, but Rails is going to give us this error:

`ActiveModel::ForbiddenAttributesError`

**What caused this error? We are not allowed to do mass assignment without strong params! When we passed a hash in to `Comment.new`, we were trying to mass assign attributes without specifying which attributes to allow.**

Here's how we fix this:

```ruby
class CommentsController < ApplicationController
  def create
    @comment = Comment.new(comment_params)
    @comment.post_id = params[:post_id]
    @comment.save
    redirect_to post_path(@comment.post)
  end

  private

    def comment_params
      params.require(:comment).permit(:content)
    end
end
```

Now it works but our comments aren't showing. Let's show them:

add this to the view for posts/show

```
<h3>Comments:</h3>
<ul>
  <% @post.comments.each do |comment| %>
  <li><%= comment.content %></li>
  <% end %>
</ul>
```

## Refactoring

How can we nest `post_id` under `comment` so we can mass assign it along with the content?

We need a hidden field.

add this to the comment form:

```
<%= f.hidden_field :post_id, value: @post.id %>
```

In order to see if that worked, we need to inspect the form and then we see this:

`<input value="1" type="hidden" name="comment[post_id]" id="comment_post_id">`

Now `post_id` will be nested under `comment` and we can add it to our `comment_params`.

The final controller code:

```ruby
class CommentsController < ApplicationController
  def create
    @comment = Comment.create(comment_params)
    redirect_to post_path(@comment.post)
  end

  private

    def comment_params
      params.require(:comment).permit(:content, :post_id)
    end
end
```
