## `MovieCreate.tsx`

This file contains the `MovieCreate` component, which is responsible for creating a new movie entry. Here's an explanation of its structure and functionality:

1. **Imports**: The file imports necessary modules and components from React, React Intl, and other files.

2. **Hooks**: The component utilizes hooks like `useHistory`, `useLocation`, `useMemo`, and custom hooks like `useToast` and `useMovieCreate` for managing navigation, location, state, and performing specific actions.

3. **State**:
   - `frontImage`: A state to manage the front image of the new movie.
   - `backImage`: A state to manage the back image of the new movie.
   - `encodingImage`: A state indicating whether an image is being encoded.

4. **Functions**:
   - `onSave`: An async function triggered when saving movie details after creation.
   - `renderFrontImage` and `renderBackImage`: Functions to render the front and back images of the new movie.

5. **Rendering**:
   - The component renders elements including movie images, a movie edit panel, and buttons for submitting and canceling the creation process.

### Example Modification:
```jsx
// Example modification: Adding validation to the movie name field

// Inside MovieCreate component, add validation for the movie name field.
// For instance, you can check if the movie name is not empty before allowing submission.

const MovieCreate: React.FC = () => {
  const history = useHistory();
  const intl = useIntl();
  const Toast = useToast();

  const location = useLocation();
  const query = useMemo(() => new URLSearchParams(location.search), [location]);
  const movie = {
    name: query.get("q") ?? undefined,
  };

  // Editing movie state
  const [frontImage, setFrontImage] = useState<string | null>();
  const [backImage, setBackImage] = useState<string | null>();
  const [encodingImage, setEncodingImage] = useState<boolean>(false);

  const [createMovie] = useMovieCreate();

  async function onSave(input: GQL.MovieCreateInput) {
    if (!input.name) {
      Toast.error("Movie name is required.");
      return;
    }
    
    const result = await createMovie({
      variables: { input },
    });
    if (result.data?.movieCreate?.id) {
      history.push(`/movies/${result.data.movieCreate.id}`);
      Toast.success(
        intl.formatMessage(
          { id: "toast.created_entity" },
          { entity: intl.formatMessage({ id: "gallery" }).toLocaleLowerCase() }
        )
      );
    }
  }

  function renderFrontImage() {
    if (frontImage) {
      return (
        <div className="movie-image-container">
          <img alt="Front Cover" src={frontImage} />
        </div>
      );
    }
  }

  function renderBackImage() {
    if (backImage) {
      return (
        <div className="movie-image-container">
          <img alt="Back Cover" src={backImage} />
        </div>
      );
    }
  }

  // TODO: CSS class
  return (
    <div className="row">
      <div className="movie-details mb-3 col">
        <div className="logo w-100">
          {encodingImage ? (
            <LoadingIndicator
              message={intl.formatMessage({ id: "actions.encoding_image" })}
            />
          ) : (
            <div className="movie-images">
              {renderFrontImage()}
              {renderBackImage()}
            </div>
          )}
        </div>

        <MovieEditPanel
          movie={movie}
          onSubmit={onSave}
          onCancel={() => history.push("/movies")}
          onDelete={() => {}}
          setFrontImage={setFrontImage}
          setBackImage={setBackImage}
          setEncodingImage={setEncodingImage}
        />
      </div>
    </div>
  );
};
```

### Explanation:

Users won't be able to create a movie entry without providing a valid name.