Table users {
  user_id integer [primary key]
  username varchar
  email varchar
  password varchar
  status varchar
  profile_image varchar
  cover_image varchar
  updated_at timestamp
  updated_by integer
  created_at timestamp
  created_by integer 
  deleted_at timestamp
}

Table favorites {
  fav_id integer [primary key]
  user_id integer 
  movie_id integer
  updated_at timestamp
  updated_by integer
  created_at timestamp
  created_by integer 
  deleted_at timestamp 
}

Table movies {
  movie_id integer [primary key]
  title varchar
  description varchar
  release_date date
  rating integer
  runtime integer
  thumbnailUrl varchar
  updated_at timestamp
  updated_by integer
  created_at timestamp
  created_by integer 
  deleted_at timestamp
}

Table galleries {
  gallery_id interger [primary key]  
  movie_id interger
  artist_id integer
  img_name varchar
  img_url varchar
  img_alt varchar
  updated_at timestamp
  updated_by integer
  created_at timestamp
  created_by integer 
  deleted_at timestamp
}

Table casts {
  mov_artist_id integer [primary key]
  artist_id integer
  movie_id integer
  updated_at timestamp
  updated_by integer
  created_at timestamp
  created_by integer 
  deleted_at timestamp
}

Table artists {
  artist_id integer [primary key]
  name varchar
  birthday date
  bio varchar
  hometown varchar
  updated_at timestamp
  updated_by integer
  created_at timestamp
  created_by integer 
  deleted_at timestamp
}

Table movie_genres {
  movie_genres_id integer [primary key]
  movie_id integer
  genres_id integer
  updated_at timestamp
  updated_by integer
  created_at timestamp
  created_by integer 
  deleted_at timestamp
}

Table genres {
  genres_id integer [primary key]
  name integer
  updated_at timestamp
  updated_by integer
  created_at timestamp
  created_by integer 
  deleted_at timestamp
}

Table comments {
  comment_id integer [primary key]
  movie_id integer
  user_id integer
  content varchar
  updated_at timestamp
  updated_by integer
  created_at timestamp
  created_by integer 
  deleted_at timestamp
}


Ref: galleries.artist_id > artists.artist_id

Ref: galleries.movie_id > movies.movie_id

Ref: comments.movie_id > movies.movie_id

Ref: comments.user_id > users.user_id

Ref: movie_genres.movie_id <> movies.movie_id

Ref: movie_genres.genres_id > genres.genres_id

Ref: favorites.user_id > users.user_id

Ref: favorites.movie_id > movies.movie_id

Ref: casts.movie_id > movies.movie_id 

Ref: casts.artist_id > artists.artist_id

[Deca Movie Insight_20241229.pdf](https://github.com/user-attachments/files/18269568/Deca.Movie.Insight.pdf)
