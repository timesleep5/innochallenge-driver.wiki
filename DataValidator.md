The DataValidator class provides schema and integrity validation for data entries (e.g., trucks, trailers, and truck drivers). It ensures that:

    The input dictionary contains only the required keys (id, type, active).

    Field values match expected formats and types.

    The id field starts with a valid prefix based on the type.

    The id exists in the backend system by querying the appropriate API endpoint.

This class also checks integrity across fields, e.g. that the id is properly formatted with respect to the given type.